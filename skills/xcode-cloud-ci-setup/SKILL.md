---
name: xcode-cloud-ci-setup
description: "Set up Xcode Cloud CI for iOS (Tuist or Xcode) repositories with ci_scripts/ci_post_clone.sh, Tuist authentication, GPG/git-secret key extraction when migrating from GitHub Actions, Start Conditions, and safe GitHub Actions deprecation."
---

# Xcode Cloud CI Setup

Set up Xcode Cloud PR CI (and optional Archive/TestFlight decryption) for iOS projects, including smooth migration from GitHub Actions workflows that use Tuist and `git-secret` / GPG.

## When to Use
- Adding Xcode Cloud PR CI (`Build & Test`) or Archive/TestFlight workflows to an iOS repository.
- Migrating iOS CI/CD away from GitHub Actions macOS runners to Xcode Cloud.
- Troubleshooting `ci_scripts/ci_post_clone.sh` failures on Xcode Cloud (Tuist auth, `mise`, GPG decryption, or Start Conditions).

## 1. Inspect the Repository First
Before writing `ci_scripts/ci_post_clone.sh`, inspect:
1. **Build system**: Check for `.mise.toml`, `Tuist.swift`, `Workspace.swift`, and `Projects/*/Project.swift` (Tuist) vs `.xcworkspace` / `.xcodeproj` (plain Xcode).
2. **Tuist authentication**: Check `Tuist.swift` for `fullHandle` alongside `registryEnabled: true` or `enableCaching: true`. Unlike GitHub Actions (which can use OIDC), Xcode Cloud requires a `TUIST_TOKEN` secret environment variable.
3. **Encrypted files / GPG in GitHub Actions**: Check `.github/workflows/*.yml` and `.gitsecret/` for `git secret reveal`, `GPG_PRIVATE_KEY`, `GPG_PRIVATE_PWD`, or archive unpack steps (e.g. `unzip ... Content.zip`).
4. **Folder references**: Check `Project.swift` for resource directories that are gitignored / decrypted at build time so PR builds can either decrypt them or create an empty placeholder directory.

## 2. Create `ci_scripts/ci_post_clone.sh`
Xcode Cloud automatically runs `ci_scripts/ci_post_clone.sh` after cloning the repository and before Build/Test/Archive.

Requirements:
- Must be executable (`chmod +x ci_scripts/ci_post_clone.sh`).
- Must use `set -euo pipefail` and resolve `REPO_ROOT="${CI_PRIMARY_REPOSITORY_PATH:-$(cd "$(dirname "$0")/.." && pwd)}"`.
- Must disable Homebrew auto-update/cleanup (`HOMEBREW_NO_AUTO_UPDATE=1`, `HOMEBREW_NO_INSTALL_CLEANUP=1`) and add Homebrew + `mise` shims to `PATH`.
- Must skip headless Xcode plugin/macro fingerprint prompts (note Apple's intentional `Validatation` spelling in the plugin key).

### Standard Template (Tuist + Optional GPG / `git-secret`)
```bash
#!/bin/bash
set -euo pipefail

REPO_ROOT="${CI_PRIMARY_REPOSITORY_PATH:-$(cd "$(dirname "$0")/.." && pwd)}"
cd "$REPO_ROOT"

export HOMEBREW_NO_AUTO_UPDATE=1
export HOMEBREW_NO_INSTALL_CLEANUP=1
export PATH="/opt/homebrew/bin:/usr/local/bin:$HOME/.local/share/mise/shims:$HOME/.local/bin:$PATH"

# Skip Xcode macro/plugin fingerprint prompts on headless Xcode Cloud runners.
defaults write com.apple.dt.Xcode IDESkipPackagePluginFingerprintValidatation -bool YES
defaults write com.apple.dt.Xcode IDESkipMacroFingerprintValidation -bool YES

# 1. Install mise if missing and install pinned Tuist from .mise.toml.
if ! command -v mise >/dev/null 2>&1; then
    curl -fsSL https://mise.run | sh
fi

mise trust "$REPO_ROOT/.mise.toml"
mise install

# 2. Decrypt git-secret files when GPG secrets are configured (optional).
#    Adapt paths/unzip step to the repository's encrypted assets, or remove if unused.
if [ ! -d "Projects/App/Resources/Content" ]; then
    if [ -n "${GPG_PRIVATE_KEY:-}" ] && [ -n "${GPG_PRIVATE_PWD:-}" ]; then
        if ! command -v git-secret >/dev/null 2>&1; then
            brew install git-secret
        fi
        GPG_KEY_FILE="$(mktemp)"
        trap 'rm -f "$GPG_KEY_FILE"' EXIT
        printf '%s' "$GPG_PRIVATE_KEY" | base64 --decode > "$GPG_KEY_FILE"
        gpg --batch --no-tty --yes --import "$GPG_KEY_FILE"
        git secret reveal -p "$GPG_PRIVATE_PWD"
        unzip -o Projects/App/Content.zip -d Projects/App/Resources
    else
        mkdir -p Projects/App/Resources/Content
    fi
fi

# 3. Fetch Tuist SPM dependencies and generate the workspace.
mise x -- tuist install
mise x -- tuist generate --no-open --cache-profile none
```

> **Headless GPG note**: If `gpg --batch --no-tty --yes --import` fails on a passphrase-protected key under GnuPG 2.4+ waiting for pinentry, add `--pinentry-mode loopback --passphrase "$GPG_PRIVATE_PWD"`.

## 3. Guide the User on Required Xcode Cloud Secrets
Whenever the repo needs Tuist auth or GPG decryption, proactively tell the user the exact commands to generate/extract the secrets and where to paste them (App Store Connect → Xcode Cloud → Workflow → **Environment Variables**, checking **Secret**).

### A. Tuist Token (when `Tuist.swift` uses `fullHandle` + registry/caching)
If `ci_post_clone.sh` fails with `Token for Tuist was not found. Run 'tuist auth login' to authenticate yourself.`, have the user run on their Mac:
```bash
tuist project tokens create <org>/<project>
```
Then add `TUIST_TOKEN` as a **Secret** environment variable in Xcode Cloud. Tuist reads `TUIST_TOKEN` automatically.

### B. GPG Private Key (when GitHub Actions CI uses `git-secret` / GPG)
If `.github/workflows/` uses `GPG_PRIVATE_KEY` / `GPG_PRIVATE_PWD` and `git secret reveal`, proactively guide the user to extract their private key in the single-line base64 format expected by `ci_post_clone.sh`:

1. On their Mac inside the repository, find the key ID or email registered with `git-secret`:
   ```bash
   git secret whoknows
   gpg --list-secret-keys --keyid-format=long
   ```
2. Export the armored private key, base64-encode on a single line, and copy to the clipboard:
   ```bash
   gpg --export-secret-keys --armor <KEY_ID_OR_EMAIL> | base64 | tr -d '\n' | pbcopy
   ```
3. In App Store Connect → Xcode Cloud → Workflow → **Environment Variables**, add both as **Secret**:
   - `GPG_PRIVATE_KEY` — paste from clipboard
   - `GPG_PRIVATE_PWD` — GPG private key passphrase

## 4. Configure Xcode Cloud Workflow & Start Conditions
Guide the user to configure the workflow in App Store Connect / Xcode:
- **Start Condition (PR CI)**: add **Pull Request Changes** (*풀 요청 변경 사항*) with **Source Branch**: Any branch, **Target Branch**: `main`.
  - **Common gotcha**: **Manual Start - Pull Request** (*수동 시작 - 풀 요청*, hand icon) only allows manually clicking Start Build on a PR — it does **not** auto-trigger builds when PRs are opened or updated. Always use **Pull Request Changes** (*풀 요청 변경 사항*) for automatic PR CI.
- **Action**: Test (iOS) — Workspace `<name>.xcworkspace`, Scheme `<AppScheme>`.

## 5. Safely Deprecate Redundant GitHub Actions Workflows
- Do **not** disable or delete existing GitHub Actions workflows until Xcode Cloud has run and passed on a real PR.
- Once Xcode Cloud is verified, prefer **disabling** rather than deleting (unless the user asks to remove them):
  - Keep `workflow_dispatch:` if manual fallback is useful, and remove automatic `push`/`pull_request` triggers.
  - Disable unused workflows in GitHub Actions (`gh workflow disable <workflow>`), including any scheduled `cache-warmup.yml` that only warms GitHub Actions SPM caches.

## 6. Verification Checklist
- `bash -n ci_scripts/ci_post_clone.sh` passes and `test -x ci_scripts/ci_post_clone.sh` is true.
- Never commit, print, or log secret values (`TUIST_TOKEN`, `GPG_PRIVATE_KEY`, `GPG_PRIVATE_PWD`).
- Confirm a test PR automatically triggers Xcode Cloud and passes the Test action.
