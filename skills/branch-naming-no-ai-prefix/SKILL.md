---
name: branch-naming-no-ai-prefix
description: "Git branch naming convention that forbids including agent or AI service names in branch names whenever creating branches or opening PRs."
---

# Git Branch Naming (No Agent / AI Service Names)

Keep git branch names focused on the change itself — never include an agent name, AI service name, or bot identifier anywhere in a branch name.

## When to Use
- **Whenever creating a new git branch** for any feature, fix, refactor, chore, docs, or release task.
- **Overrides default agent branch templates** (such as `devin/<timestamp>-<slug>`, `claude/...`, `codex/...`, `copilot/...`).

## Rules

1. **No agent or AI service names anywhere in the branch name**:
   Do not use prefixes, segments, or suffixes such as:
   - `devin`, `claude`, `anthropic`, `codex`, `openai`, `copilot`, `cursor`, `amp`, `opencode`, `ai`, `bot`, `agent`

2. **Use conventional, descriptive branch names**:
   - `feat/<short-slug>` — new features
   - `fix/<short-slug>` — bug fixes
   - `refactor/<short-slug>` — code refactoring
   - `chore/<short-slug>` — maintenance, dependencies, assets
   - `docs/<short-slug>` — documentation updates
   - `ci/<short-slug>` — CI/CD workflow changes
   - `a.b.c` — release branches (when the repo uses version-numbered release branches)

## Examples

```text
# BAD
devin/1798184313-centralize-active-scene
claude/fix-login-bug
ai/add-analytics

# GOOD
refactor/centralize-active-scene
fix/login-bug
feat/core-funnel-analytics
```
