# dev-skills

Reusable agent skills compatible with [`npx skills`](https://github.com/vercel-labs/skills) (Claude Code, Codex, Amp, OpenCode, Devin).

## Available Skills

### `app-ux-review`
Structured product, UX, and branding audit for mobile or web apps across 5 evidence-backed lenses:
1. **Users**: concrete personas, trigger moments, jobs-to-be-done
2. **Requirements**: core + baseline expectations and current gaps
3. **User Flow**: end-to-end journeys and friction/dead-end points
4. **Issues**: `P0/P1/P2` prioritized improvement points with file/screen locations and concrete fixes
5. **Branding**: app icon, color/semantic tokens, dark-mode contrast, platform consistency, and Top 3 next actions

### `ios-makefile-setup`
Set up a lean, zero-redundancy `Makefile` with 1-letter aliases (`h`, `i`, `g`, `b`, `t`, `c`) and composable combinations (`ig`, `cg`, `cig`, `bt`) for iOS (Tuist or Xcode) projects, keeping `clean` strictly repo-local (never running global `tuist clean`).

### `swiftui-tap-target-hygiene`
Prevent dead tap areas in SwiftUI buttons, disclosure toggles, and list rows by enforcing full-row `.contentShape(Rectangle())`, `.frame(maxWidth: .infinity)`, and Apple HIG touch targets.

### `branch-naming-no-ai-prefix`
Git branch naming convention that forbids including agent or AI service names (e.g. `devin/`, `claude/`, `codex/`, `copilot/`, `ai/`) in branch names, using clean conventional names like `feat/<slug>` or `fix/<slug>` instead.

### `ios-privacy-manifest-hygiene`
Author and semantically validate iOS `PrivacyInfo.xcprivacy` files per Apple TN3181 (`NSPrivacyTracking` / `NSPrivacyTrackingDomains` invariants, SDK manifest separation, and pre-archive validation) to prevent App Store Connect `ITMS-91064` and `ITMS-91056` rejections.

### `ios-xcode-cloud-tuist-fastlane`
Set up Xcode Cloud (`ci_post_clone.sh` + `ci_post_xcodebuild.sh`) and a metadata-only Fastlane `setup_store` lane (`skip_binary_upload: true`) for Tuist + `mise` iOS projects, documenting workflow gotchas and secret handling.

## Installation

Install with the [`skills`](https://github.com/vercel-labs/skills) CLI:

```bash
# Install all skills from this repo
npx skills add 2sem/dev-skills

# Install only app-ux-review
npx skills add 2sem/dev-skills --skill app-ux-review

# Install globally
npx skills add 2sem/dev-skills --skill app-ux-review -g
```
