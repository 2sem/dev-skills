---
name: app-ux-review
description: "Structured product, UX, and branding audit for any mobile or web app across 5 lenses: users, requirements, user flow, prioritized issues, and design/theme consistency."
---

# App UX & Branding Review

Audit an application from a real user's perspective using **direct evidence from both source code and rendered UI** (screenshots, simulator, or live preview). Produce a concise, actionable report that can immediately drive the next PR.

## When to Use
- After shipping an MVP, major feature, or redesign, to evaluate product-market fit, UX friction, and visual consistency.
- When asked to review an app's users, requirements, user flows, improvement points, or branding/theme alignment.

## Evidence-First Rule
Never audit from a README or assumptions alone. Before writing the report:
1. **Inspect the codebase**: entry points, navigation/tabs, core screens, data sources (static vs remote), persistence, assets (`AppIcon`, colors, theme tokens).
2. **Inspect rendered UI**: view existing screenshots or capture fresh screenshots of every primary screen/tab and key states (empty, active/highlighted, sheet/modal, dark mode if available). If no running UI is available on the current machine, state explicitly what was verified from code only.
3. **Ground every finding**: cite the observed screen state or file path; separate verified facts from hypotheses.

## 5-Step Audit Workflow

### 1. Users (타깃 사용자)
Identify 2–4 concrete user personas who would actually open this app.
- For each persona, state **who they are**, the **trigger moment** (when/why they open it), and their **core job-to-be-done**.
- Avoid generic labels ("general users").

### 2. Requirements (사용자 기대 요구사항 & 갭)
List what those users expect for the app to feel trustworthy and complete.
- Cover both **core functional expectations** (accuracy, key calculations/workflows) and **baseline quality expectations** (data freshness, persistence, offline resilience, deep-links/notifications where relevant).
- Explicitly mark what is **already met** vs **missing/partial (gap)**.

### 3. User Flow (핵심 사용 흐름 & 마찰 지점)
Trace 2–4 primary end-to-end journeys (`진입 → 핵심 액션 → 결과/다음 행동`).
- Verify each step against actual navigation code and screenshots.
- Call out **dead-ends, redundant taps, or missing handoffs** (e.g. showing a result with no way to act on it).

### 4. Issues (우선순위별 개선점)
List concrete improvement points observed in code or rendered UI.
- Tag each issue with severity:
  - **P0**: crash, broken core flow, unreadable/clipped primary content.
  - **P1**: noticeable UX friction, confusing visual states, duplicate UI, wrong sort/default, stale hardcoded data.
  - **P2**: polish, convenience features (reminders, streaks, shortcuts).
- Include **exact location** (screen/file) and a **concrete fix** — never vague advice ("improve UX").

### 5. Branding (디자인·테마 일관성)
Evaluate whether the app maintains a cohesive design system and brand identity:
- **Brand identity**: App icon presence (check for placeholder assets), launch screen, first-run onboarding clarity.
- **Visual tokens**: Consistent accent/semantic colors (avoid mixing primary/success/warning meanings), surface radii, spacing, and typography hierarchy.
- **Platform & accessibility**: Native conventions (iOS HIG / Material), header display mode consistency across tabs, dark-mode contrast for bright brand colors.

### 6. Next Actions (실행 우선순위 Top 3)
Close with the top 3 highest-ROI improvements ordered by user impact vs effort, ready to turn into a follow-up PR.

## Output Style
- Match the user's language.
- Keep each bullet to 1–2 crisp sentences; lead with the concrete finding.
- Do not narrate files read or commands run — report only the audit findings and fixes.
