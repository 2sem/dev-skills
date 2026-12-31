---
name: ios-xcode-cloud-tuist-fastlane
description: "Set up Xcode Cloud (as primary or backup CI/release pipeline) for Tuist + mise + Fastlane iOS projects with automatic workspace generation and App Store metadata sync."
---

# Xcode Cloud + Tuist + Fastlane Setup (iOS)

Bootstrap Xcode Cloud on a Tuist iOS repository so it can archive and upload builds cleanly (e.g. as a backup when GitHub Actions macOS quota or hosted runners are unavailable) and sync App Store metadata/screenshots via Fastlane without binary upload collisions.

## When to Use
- Adding Xcode Cloud support to a Tuist + `mise` iOS project.
- Pairing Xcode Cloud (archive/upload) with Fastlane (metadata/screenshots) via `ci_scripts/`.
- Adding a metadata-only Fastlane lane (`skip_binary_upload: true`) that works alongside Xcode Cloud.

## 1. Repository Files

Xcode Cloud automatically discovers custom scripts at exact paths under `ci_scripts/` at the repo root (no UI wiring needed; both must be `chmod +x`).

### `ci_scripts/ci_post_clone.sh` (Tuist Bootstrap)

Runs immediately after `git clone` and before Xcode Cloud reads the workspace or scheme:

```bash
#!/bin/bash
set -euo pipefail

REPO_ROOT="${CI_PRIMARY_REPOSITORY_PATH:-$(cd "$(dirname "$0")/.." && pwd)}"
cd "$REPO_ROOT"

if ! command -v mise >/dev/null 2>&1; then
  HOMEBREW_NO_AUTO_UPDATE=1 brew install mise
fi

export PATH="$HOME/.local/share/mise/shims:$PATH"

mise trust "$REPO_ROOT/mise.toml" || true
mise install

mise exec -- tuist install
# Use --cache-profile none so Release archives compile from source and emit full dSYMs.
mise exec -- tuist generate --no-open --cache-profile none

# Run any post-generate patch script (e.g. package deployment target fixer) if present.
if [[ -x "$REPO_ROOT/tools/fix-package-deployment-targets.sh" ]]; then
  "$REPO_ROOT/tools/fix-package-deployment-targets.sh"
fi
```

### `ci_scripts/ci_post_xcodebuild.sh` (Optional Fastlane Metadata Sync)

Runs after `xcodebuild` finishes and **before** Xcode Cloud uploads/processes the binary in App Store Connect:

```bash
#!/bin/bash
set -euo pipefail

# Only sync App Store metadata/screenshots after a successful Archive build.
if [[ "${CI_XCODEBUILD_ACTION:-}" != "archive" ]] || [[ "${CI_XCODEBUILD_EXIT_CODE:-1}" != "0" ]]; then
  exit 0
fi

if [[ -z "${IOS_API_KEY:-}" ]]; then
  echo "IOS_API_KEY is not set; skipping Fastlane App Store metadata sync."
  exit 0
fi

REPO_ROOT="${CI_PRIMARY_REPOSITORY_PATH:-$(cd "$(dirname "$0")/.." && pwd)}"
cd "$REPO_ROOT"

KEY_FILE="$(mktemp)"
trap 'rm -f "$KEY_FILE"' EXIT

# Accept either raw JSON or base64-encoded Fastlane App Store Connect API key JSON.
if [[ "${IOS_API_KEY}" == \{* ]]; then
  printf '%s' "$IOS_API_KEY" > "$KEY_FILE"
else
  printf '%s' "$IOS_API_KEY" | base64 --decode > "$KEY_FILE"
fi

if ! command -v fastlane >/dev/null 2>&1; then
  HOMEBREW_NO_AUTO_UPDATE=1 brew install fastlane
fi

# ci_post_xcodebuild runs before Apple processes the binary, so default submit_for_review to false.
IOS_KEY_PATH="$KEY_FILE" \
SUBMIT_FOR_REVIEW="${SUBMIT_FOR_REVIEW:-false}" \
fastlane ios setup_store
```

### `fastlane/Fastfile` (`setup_store` lane)

Add a metadata-only lane (`skip_binary_upload: true`) that reads `MARKETING_VERSION` directly from `Project.swift` so it works even without a generated `.xcodeproj`:

```ruby
def project_marketing_version
  project_swift = File.expand_path("../Project.swift", __dir__)
  return nil unless File.exist?(project_swift)

  File.read(project_swift)[/"MARKETING_VERSION":\s*"([^"]+)"/, 1]
end

def truthy?(value)
  value == true || value.to_s.downcase == "true"
end

lane :setup_store do |options|
  load_ios_configs

  app_version = options[:app_version] || ENV["APP_VERSION"] || project_marketing_version
  build_number = options[:build_number] || ENV["BUILD_NUMBER"]
  submit = truthy?(options.key?(:submit) ? options[:submit] : ENV["SUBMIT_FOR_REVIEW"])
  skip_screenshots = truthy?(options.key?(:skip_screenshots) ? options[:skip_screenshots] : ENV["SKIP_SCREENSHOTS"])

  params = {
    api_key_path: @api_key_path,
    app_identifier: @app_bundle_id,
    skip_binary_upload: true,
    metadata_path: "./fastlane/metadata",
    screenshots_path: "./fastlane/screenshots",
    skip_metadata: false,
    skip_screenshots: skip_screenshots,
    overwrite_screenshots: !skip_screenshots,
    force: true,
    submit_for_review: submit,
    submission_information: { export_compliance_uses_encryption: false },
    run_precheck_before_submit: false
  }
  params[:app_version] = app_version.to_s if app_version && !app_version.to_s.empty?
  params[:build_number] = build_number.to_s if build_number && !build_number.to_s.empty?

  upload_to_app_store(params)
end
```

## 2. Xcode Cloud Workflow Configuration

1. Generate the workspace locally once (`make generate` / `tuist generate`) and open it in Xcode so the workflow wizard can see the schemes.
2. Open **Product → Xcode Cloud → Create Workflow** and grant GitHub access.
3. Ignore the warning *"The scheme may only exist locally"* — `ci_post_clone.sh` generates the git-ignored workspace and schemes before the build starts.
4. **Start Conditions for `a.b.c` release branches**: Xcode Cloud does not support regex or `*.*.*` globs. Use **Branches Beginning With** (e.g. `3.`) or remove start conditions and trigger **Start Build** manually when using Xcode Cloud as a backup.
5. **Actions**: **Archive — iOS**, Deployment Preparation = **TestFlight and App Store**.
6. **Secret Environment Variable** (for `ci_post_xcodebuild.sh`):
   - Name: **`IOS_API_KEY`** (exact name; not `IOS_KEY_PATH`), checked **Secret**.
   - Value: single-line base64 of the Fastlane ASC API key JSON (`base64 -i ios.key | tr -d '\n'`), or raw JSON.
   - Click **Save** before starting a build (queued builds do not pick up newly added env vars).

## 3. Platform Constraints to Remember

- **No post-processing hook**: Xcode Cloud has no hook after App Store Connect finishes processing the uploaded binary (`ci_post_xcodebuild.sh` finishes *before* upload, and uploading the `.ipa` inside it collides with Xcode Cloud's own upload). Final review submission must happen after processing: in App Store Connect, via `fastlane ios setup_store app_version:<ver> build_number:<N> submit:true`, or via an external runner (e.g. GitHub Actions / ASC webhook).
- **No OIDC & no custom directory cache**: Every Xcode Cloud build runs on a clean VM (no `actions/cache`, no OIDC tokens). Keep `--cache-profile none` for Release archives; if PR CI needs Tuist remote cache, set a static `TUIST_TOKEN` secret env var.
- **macOS unit test scheme signing (Tuist 4.221+)**: Ensure the unit-test scheme's `buildAction` only lists test/core targets (`["GameCore", "GameCoreTests"]`), not the iOS app target, so `tuist test <TestScheme> --platform macOS` does not require a development team.
