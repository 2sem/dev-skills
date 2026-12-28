---
name: swiftui-tap-target-hygiene
description: "Prevent dead tap areas in SwiftUI buttons, disclosure toggles, and list rows by enforcing full-row hit testing (.contentShape(Rectangle())), frame expansion, and Apple HIG touch targets whenever writing or reviewing SwiftUI views."
---

# SwiftUI Tap Target Hygiene

Prevent the classic SwiftUI bug where a row or disclosure `Button` only responds to taps on its text and chevron icon while ignoring taps on the blank `Spacer()` or trailing area.

## When to Use
- **Whenever writing new SwiftUI interactive views** (disclosure headers, accordion rows, list/sheet rows, icon buttons, custom cards).
- **Whenever reviewing or auditing SwiftUI PRs** for touch-target or UX friction.

## Why It Happens
In SwiftUI, `Spacer()` and transparent areas inside a `Button` label (especially with `.buttonStyle(.plain)` or custom `onTapGesture`) do **not** participate in hit-testing unless the label has an opaque background or an explicit `.contentShape(...)`.

## Rules

1. **Full-row hit-testing on `HStack` / `VStack` buttons**:
   Whenever a `Button` label contains a `Spacer()`, multiple columns, or short text inside a row (e.g. a tip/accordion toggle or picker row), apply:
   ```swift
   .frame(maxWidth: .infinity, alignment: .leading)
   .contentShape(Rectangle())
   ```
   **inside the `label:` closure** (before `.buttonStyle(.plain)`).

2. **Comfortable touch height (Apple HIG 44pt target)**:
   Compact `.caption` or `.footnote` disclosure rows and icon-only buttons are too thin to tap reliably. Add vertical/horizontal padding **inside** the `label:` before `.contentShape(Rectangle())` (e.g., `.padding(.vertical, 6)` or `.frame(minWidth: 44, minHeight: 44)`).

3. **Match container shape for styled cards/chips**:
   For rounded cards or pills without a solid fill (e.g. stroked-only containers), add `.contentShape(RoundedRectangle(cornerRadius: R))` or `.contentShape(Capsule())` so the entire outlined interior is tappable.

4. **Prefer `Button` over `onTapGesture`**:
   Use `Button` (with `.buttonStyle(.plain)` when custom-styled) instead of `.onTapGesture` so VoiceOver, keyboard navigation, and press feedback work automatically.

## Before / After Example

```swift
// BAD: only the icon, text, and chevron are tappable; tapping the middle Spacer does nothing.
Button {
    isExpanded.toggle()
} label: {
    HStack(spacing: 6) {
        Image(systemName: "lightbulb.fill")
        Text("진행 팁 보기")
        Spacer()
        Image(systemName: isExpanded ? "chevron.up" : "chevron.down")
    }
}
.buttonStyle(.plain)

// GOOD: entire row width + vertical padding is tappable.
Button {
    isExpanded.toggle()
} label: {
    HStack(spacing: 6) {
        Image(systemName: "lightbulb.fill")
        Text("진행 팁 보기")
        Spacer()
        Image(systemName: isExpanded ? "chevron.up" : "chevron.down")
    }
    .padding(.vertical, 6)
    .frame(maxWidth: .infinity, alignment: .leading)
    .contentShape(Rectangle())
}
.buttonStyle(.plain)
```

## Quick Pre-PR Audit
Before opening a PR with SwiftUI changes, grep for `.buttonStyle(.plain)` and `onTapGesture` across the UI target:
- For every hit whose label is an `HStack`/`VStack` without a filled `.background(...)`, verify it has `.frame(maxWidth: .infinity, ...)` and `.contentShape(Rectangle())`.
- For every icon-only `Button`, verify its tappable area is comfortably sized (padding or `minWidth`/`minHeight`).
