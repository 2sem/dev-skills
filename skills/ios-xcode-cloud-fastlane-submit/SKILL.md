---
name: ios-xcode-cloud-fastlane-submit
description: "Set up and run a hybrid iOS App Store release workflow where Xcode Cloud builds and uploads the binary (including Tuist + temporary keychain fix) and a lightweight ubuntu-latest GitHub Actions Fastlane workflow submits the already-uploaded build for review."
---

# iOS Xcode Cloud + Fastlane Submit-Only Release Workflow

Use Xcode Cloud to build, archive, and upload iOS builds to App Store Connect, and use a fast, lightweight `ubuntu-latest` GitHub Actions workflow (`fastlane ios submit` with `skip_binary_upload: true`) to attach release notes from the open release branch and submit the already-uploaded build for App Store review.

## When to Use
- Setting up Xcode Cloud CI (`ci_scripts/ci_post_clone.sh`) for a Tuist iOS project (including private Swift Package registries like `tuist.dev` and optional `git-secret` decryption).
- Adding a submit-only Fastlane lane and GitHub Actions workflow to submit builds uploaded via Xcode Cloud without burning macOS runner minutes or re-uploading an `.ipa`.
- Submitting an already-uploaded iOS build `a.b.c (N)` for App Store review while keeping the `a.b.c` release PR open until Apple approves.

## 1. Release Branch & PR Convention
1. Name the release branch exactly `a.b.c` (no `release/` or `v` prefix).
2. On `a.b.c`, bump `MARKETING_VERSION` (e.g. `app.debug.xcconfig`, `app.release.xcconfig`) and update `fastlane/metadata/*/release_notes.txt`.
3. Open a release PR from `a.b.c` into `main` and **keep it open until Apple approves** the version in App Store Connect.
4. Archive and upload the build from `a.b.c` (via Xcode Cloud). Any fixes requested by App Review go onto `a.b.c`.
5. Merge the `a.b.c` PR into `main` and push tag `a.b.c` only after Apple approval.

## 2. Xcode Cloud Post-Clone Script (`ci_scripts/ci_post_clone.sh`)
For Tuist projects on Xcode Cloud:
- Install pinned tools via `mise` (`mise install` → `mise x -- tuist ...`).
- Decrypt `git-secret` files only when `GPG_PRIVATE_KEY` (base64) and `GPG_PRIVATE_PWD` are present, so Build & Test workflows without release secrets still pass cleanly.
- **Work around Xcode Cloud `-25308` (`errSecInteractionNotAllowed`)**: `tuist registry login` / `swift package-registry login` fails against Xcode Cloud's locked default keychain. Create an ephemeral unlocked keychain, prepend it to the search list (preserving existing signing keychains) and set it as default during `tuist registry login` + `tuist install`.
  - **Tuist-integrated packages** (resolved inside `ci_post_clone.sh` by `tuist install`): restore the prior keychain and delete the temporary keychain in `trap cleanup EXIT`.
  - **Xcode-managed registry packages** (resolved by Xcode after `ci_post_clone.sh` exits): keep the unlocked keychain alive through `xcodebuild` (clean up on failure with `trap cleanup ERR` in `ci_post_clone.sh`, and restore/delete the keychain in `ci_scripts/ci_post_xcodebuild.sh`).

```bash
#!/usr/bin/env bash
set -euo pipefail

cd "$CI_PRIMARY_REPOSITORY_PATH"

# 1. Install mise + pinned tuist
if ! command -v mise >/dev/null 2>&1; then
  brew install mise
fi
eval "$(mise activate bash)"
mise trust
mise install

# 2. Optional git-secret decryption (required for Archive/TestFlight, optional for Build & Test)
if [[ -n "${GPG_PRIVATE_KEY:-}" && -n "${GPG_PRIVATE_PWD:-}" ]]; then
  if ! command -v git-secret >/dev/null 2>&1; then
    brew install git-secret gpg
  fi
  printf '%s' "$GPG_PRIVATE_KEY" | base64 --decode | gpg --batch --yes --import
  git secret reveal -p "$GPG_PRIVATE_PWD" -f
fi

# 3. Temporary unlocked keychain for Tuist / Swift package registry login (fixes status -25308)
PREV_DEFAULT_KEYCHAIN="$(security default-keychain -d user | tr -d ' "' || true)"
PREV_SEARCH_KEYCHAINS=()
while IFS= read -r line; do
  kc="$(printf '%s' "$line" | tr -d ' "')"
  [[ -n "$kc" ]] && PREV_SEARCH_KEYCHAINS+=("$kc")
done < <(security list-keychains -d user)

TMP_KEYCHAIN_PATH="$(mktemp -u "${TMPDIR:-/tmp}/tuist-ci-XXXXXX.keychain-db")"
TMP_KEYCHAIN_PWD="$(openssl rand -hex 24)"

cleanup() {
  if [[ ${#PREV_SEARCH_KEYCHAINS[@]} -gt 0 ]]; then
    security list-keychains -d user -s "${PREV_SEARCH_KEYCHAINS[@]}" >/dev/null 2>&1 || true
  fi
  if [[ -n "$PREV_DEFAULT_KEYCHAIN" ]]; then
    security default-keychain -d user -s "$PREV_DEFAULT_KEYCHAIN" >/dev/null 2>&1 || true
  fi
  security delete-keychain "$TMP_KEYCHAIN_PATH" >/dev/null 2>&1 || true
}
# Use EXIT when all registry packages resolve during `tuist install` below.
# For Xcode-managed registry packages resolved after post-clone, use `trap cleanup ERR`
# here and restore/delete $TMP_KEYCHAIN_PATH in `ci_scripts/ci_post_xcodebuild.sh`.
trap cleanup EXIT

security create-keychain -p "$TMP_KEYCHAIN_PWD" "$TMP_KEYCHAIN_PATH"
security set-keychain-settings -lut 21600 "$TMP_KEYCHAIN_PATH"
security unlock-keychain -p "$TMP_KEYCHAIN_PWD" "$TMP_KEYCHAIN_PATH"
security list-keychains -d user -s "$TMP_KEYCHAIN_PATH" "${PREV_SEARCH_KEYCHAINS[@]}"
security default-keychain -d user -s "$TMP_KEYCHAIN_PATH"

if [[ -n "${TUIST_TOKEN:-}" ]]; then
  mise x -- tuist registry login
fi

# 4. Install dependencies & generate workspace
mise x -- tuist install
mise x -- tuist generate --no-open
```

Ensure `chmod +x ci_scripts/ci_post_clone.sh` and validate with `bash -n ci_scripts/ci_post_clone.sh`.

**Xcode Cloud Environment Variables (Secret)**:
- `TUIST_TOKEN`: needed if using `tuist.dev` registry (`tuist project tokens create <account>/<project>`).
- `GPG_PRIVATE_KEY` (single-line base64: `gpg --export-secret-keys --armor <KEY_ID> | base64 | tr -d '\n'`) + `GPG_PRIVATE_PWD`: required for Archive/TestFlight workflows.

## 3. Fastlane Submit-Only Lane (`fastlane/Fastfile`)
Add a self-contained `:submit` lane under `platform :ios` that reads `PACKAGE_NAME` and `IOS_KEY_PATH` from the environment, skips binary upload, and selects the already-uploaded `version` + `build_number`:

```ruby
lane :submit do |options|
  package_name = ENV.fetch("PACKAGE_NAME") { UI.user_error!("PACKAGE_NAME env var is required") }
  api_key_path = ENV.fetch("IOS_KEY_PATH") { UI.user_error!("IOS_KEY_PATH env var is required") }

  version = options[:version]
  build_number = options[:build_number]
  UI.user_error!("version is required (e.g. version:2.5.1)") if version.nil? || version.to_s.empty?
  UI.user_error!("build_number is required (e.g. build_number:7)") if build_number.nil? || build_number.to_s.empty?

  upload_to_app_store(
    api_key_path: api_key_path,
    app_identifier: package_name,
    app_version: version.to_s,
    build_number: build_number.to_s,
    skip_binary_upload: true,
    submit_for_review: true,
    force: true,
    skip_screenshots: true,
    run_precheck_before_submit: false,
  )
end
```

For local runs, pass the environment variables explicitly:

```bash
PACKAGE_NAME=com.example.app IOS_KEY_PATH=api-key.json \
  fastlane ios submit version:2.5.1 build_number:7
```

Validate with `ruby -c fastlane/Fastfile` (if Ruby is available locally).

## 4. Submit-Only GitHub Actions Workflow (`.github/workflows/submit-ios.yml`)
Run on `ubuntu-latest` (no macOS runner needed; completes in ~1 minute) and accept `metadata_ref` so `fastlane/metadata/*/release_notes.txt` can be pulled directly from an unmerged `a.b.c` release branch:

```yaml
name: SUBMIT IOS

on:
  workflow_dispatch:
    inputs:
      version:
        description: 'App Store version (e.g. 2.5.1)'
        type: string
        required: true
      build_number:
        description: 'Already-uploaded build number (e.g. 7)'
        type: string
        required: true
      metadata_ref:
        description: 'Branch/tag for release_notes.txt metadata (optional, defaults to current ref)'
        type: string
        required: false
        default: ''

concurrency:
  group: ${{ github.ref }}/ios/submit
  cancel-in-progress: false

jobs:
  submit:
    runs-on: ubuntu-latest
    env:
      PRODUCT_NAME: '<product_name>'
      PACKAGE_NAME: '<bundle_identifier>'
      IOS_KEY_PATH: 'api-key.json'
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Checkout release metadata (if metadata_ref specified)
        if: ${{ inputs.metadata_ref != '' }}
        env:
          METADATA_REF: ${{ inputs.metadata_ref }}
        run: |
          git fetch origin -- "$METADATA_REF"
          git checkout --no-overlay FETCH_HEAD -- fastlane/metadata

      - name: Setup Ruby
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: '3.4'

      - name: Install fastlane
        run: gem install fastlane --no-document

      - name: Export Fastlane App Store Key
        env:
          IOS_API_KEY: ${{ secrets.IOS_API_KEY }}
        run: |
          printf '%s' "$IOS_API_KEY" | base64 --decode > "$IOS_KEY_PATH"

      - name: Submit build for App Store review
        env:
          APP_VERSION: ${{ inputs.version }}
          BUILD_NUMBER: ${{ inputs.build_number }}
        run: |
          fastlane ios submit \
            "version:$APP_VERSION" \
            "build_number:$BUILD_NUMBER"

      - name: Clean up API key
        if: always()
        run: rm -f "$IOS_KEY_PATH"
```

Replace `<product_name>` and `<bundle_identifier>` with the repository's values, and validate YAML syntax with `python3 -c 'import yaml; yaml.safe_load(open(".github/workflows/submit-ios.yml"))'`.

## 5. Submitting an Uploaded Build
Once Xcode Cloud finishes uploading build `a.b.c (N)` and App Store Connect finishes processing it:

```bash
gh workflow run submit-ios.yml --ref main \
  -f version=a.b.c \
  -f build_number=N \
  -f metadata_ref=a.b.c
```

Confirm the workflow log reports:
- `Selecting build a.b.c (N)...`
- `Successfully selected build`
- `Successfully submitted the app for review!`
- API key cleanup (`rm -f "$IOS_KEY_PATH"`) executed.
