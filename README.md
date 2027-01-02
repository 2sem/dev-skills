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

### `ios-xcode-cloud-fastlane-submit`
Hybrid iOS App Store release workflow: Xcode Cloud builds and uploads the binary (Tuist + ephemeral unlocked keychain fix for `-25308` + optional `git-secret`), and an `ubuntu-latest` GitHub Actions Fastlane workflow (`skip_binary_upload: true`) pulls release notes from the open `a.b.c` release branch and submits the already-uploaded build for review.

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
