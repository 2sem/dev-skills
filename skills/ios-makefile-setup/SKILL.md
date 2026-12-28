---
name: ios-makefile-setup
description: "Set up a lean, zero-redundancy Makefile with short aliases and composable combinations whenever creating a new iOS (Tuist or Xcode) project or auditing an existing one, without touching global caches."
---

# iOS Makefile Setup

Create a concise, daily-driver `Makefile` with 1-letter aliases and composable combinations for iOS projects (Tuist or plain Xcode).

## When to Use
- **Whenever creating/scaffolding a new iOS project** (always include `Makefile` in the initial setup).
- Setting up developer workflow shortcuts (`make ig`, `make b`, `make t`, `make cig`) in an existing iOS repo.
- Auditing and trimming bloated or redundant targets from an existing iOS `Makefile`.

## 1. Inspect the Project First
Before writing `Makefile`, check the repository to fill in exact project values:
1. **Build system**: Check for `Project.swift` / `Tuist/` (Tuist) vs `.xcworkspace` / `.xcodeproj` (plain Xcode) vs `Package.swift`.
2. **Schemes & workspace**: Read `Project.swift` (or `xcodebuild -list`) to get the exact app scheme (`SCHEME`), unit-test scheme (`TEST_SCHEME`, e.g. `UnitTests`), and workspace name (`WORKSPACE`).
3. **Local generated artifacts**: Check `.gitignore` for repo-local generated directories (`*.xcodeproj`, `*.xcworkspace`, `Derived`, `Output`, `Tuist/.build`).

## 2. Core Rules (Safety & Zero Redundancy)
- **Never run `tuist clean`**: `tuist clean` wipes Tuist's global cache shared across all local iOS projects. `clean` must delete only repo-local generated files (`rm -rf *.xcodeproj *.xcworkspace Derived Output Tuist/.build`).
- **Keep `generate` (`g`) for opening Xcode**: Locally, developers run `make g` / `make ig` / `make cig` to open Xcode, so `generate` runs `tuist generate`. Do not add a separate `open` (`o`) target; run `tuist generate --no-open` directly inside `build`.
- **No synonym targets**: Avoid aliases that duplicate combinations (e.g. skip `setup`/`s` when `ig` exists; skip `reset`/`r` when `cig` exists).
- **Skip one-off targets**: Leave out rarely run scripts (icon/screenshot generators, CI-automated metadata uploads) unless explicitly requested.
- **Tuist `build` before/after `test`**: `tuist test` regenerates the workspace for tests only, so `build` should always run `tuist generate --no-open` immediately before `tuist xcodebuild build ... CODE_SIGNING_ALLOWED=NO`.
- **Resolve `tuist` safely for macOS GNU Make 3.81**: `make` runs non-login `/bin/sh` (and GNU Make 3.81 fast-path `execvp` ignores `export PATH`), so `~/.zshrc`'s `mise activate` is not loaded. Resolve `TUIST` to an absolute path searching `~/.local/share/mise/shims`, `/opt/homebrew/bin`, `/usr/local/bin`, `~/.local/bin`, falling back to `<mise> exec -- tuist`.
- **Real tabs**: Every recipe line must be indented with a literal tab (`\t`), and every target/alias/combination must be listed in `.PHONY`.

## 3. Standard Targets & Shortcuts (Tuist iOS)

| Target | Alias | Command |
| --- | --- | --- |
| `help` (default) | `h` | Print targets, aliases, and combinations |
| `install` | `i` | `tuist install` |
| `generate` | `g` | `tuist generate` (opens Xcode) |
| `build` | `b` | `tuist generate --no-open` + `tuist xcodebuild build ... CODE_SIGNING_ALLOWED=NO` |
| `test` | `t` | `tuist test $(TEST_SCHEME) --no-selective-testing` |
| `clean` | `c` | Remove repo-local generated files only |

**Combinations**:
- `ig`: `install generate`
- `cg`: `clean generate`
- `cig`: `clean install generate`
- `bt`: `build test`

For **plain Xcode (non-Tuist)** projects, omit `install`, `generate`, `ig`, `cg`, `cig`, and keep `help` (`h`), `build` (`b`), `test` (`t`), `clean` (`c`, `xcodebuild clean` / local `DerivedData`), and `bt`.

## 4. Reference Template (Tuist iOS)

```makefile
.DEFAULT_GOAL := help

export PATH := $(PATH):$(HOME)/.local/share/mise/shims:/opt/homebrew/bin:/usr/local/bin:$(HOME)/.local/bin
TUIST_BIN   := $(shell PATH="$(PATH)" command -v tuist 2>/dev/null)
MISE_BIN    := $(shell PATH="$(PATH)" command -v mise 2>/dev/null)
ifeq ($(strip $(TUIST_BIN)),)
  ifneq ($(strip $(MISE_BIN)),)
    TUIST = "$(MISE_BIN)" exec -- tuist
  else
    TUIST = tuist
  endif
else
  TUIST = "$(TUIST_BIN)"
endif

SCHEME      := <AppScheme>
TEST_SCHEME := <UnitTestScheme>
WORKSPACE   := <WorkspaceName>.xcworkspace
DESTINATION := generic/platform=iOS Simulator

.PHONY: help h install i generate g build b test t clean c ig cg cig bt

help:
	@printf "Usage: make <target>\n\n"
	@printf "  %-10s %-6s %s\n" "Target" "Alias" "Description"
	@printf "  %-10s %-6s %s\n" "------" "-----" "-----------"
	@printf "  %-10s %-6s %s\n" "help"     "h" "Show available targets"
	@printf "  %-10s %-6s %s\n" "install"  "i" "Install SPM dependencies (tuist install)"
	@printf "  %-10s %-6s %s\n" "generate" "g" "Generate workspace and open Xcode (tuist generate)"
	@printf "  %-10s %-6s %s\n" "build"    "b" "Build for iOS Simulator (CODE_SIGNING_ALLOWED=NO)"
	@printf "  %-10s %-6s %s\n" "test"     "t" "Run unit tests (tuist test $(TEST_SCHEME))"
	@printf "  %-10s %-6s %s\n" "clean"    "c" "Remove repo-local generated files only"
	@printf "\nCombinations:\n"
	@printf "  %-10s %s\n" "ig"  "install + generate"
	@printf "  %-10s %s\n" "cg"  "clean + generate"
	@printf "  %-10s %s\n" "cig" "clean + install + generate"
	@printf "  %-10s %s\n" "bt"  "build + test"

install:
	$(TUIST) install

generate:
	$(TUIST) generate

build:
	$(TUIST) generate --no-open
	$(TUIST) xcodebuild build -workspace $(WORKSPACE) -scheme $(SCHEME) -destination '$(DESTINATION)' CODE_SIGNING_ALLOWED=NO

test:
	$(TUIST) test $(TEST_SCHEME) --no-selective-testing

clean:
	rm -rf *.xcodeproj *.xcworkspace Derived Output Tuist/.build

## Short aliases
h: help
i: install
g: generate
b: build
t: test
c: clean

## Combinations
ig: install generate
cg: clean generate
cig: clean install generate
bt: build test
```

Match the `help` description language to the repo's language (e.g. Korean or English).

## 5. Verification
1. Run `make` to verify the default `help` output formatting.
2. Dry-run every alias and combination (`for t in h i g b t c ig cg cig bt; do make -n "$t"; done`) to verify tab syntax and exact command order.
3. Update `README.md`'s local build/test snippet to mention `make ig` / `make b` / `make t` if a build section exists.
