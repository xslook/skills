# Interactions & Overlays

Smooth, predictable interactions respect muscle memory, browser conventions, and Fitts's Law.

---

## 1. Make the Full Row Clickable

Tiny underlined titles or lone `View` links force users to snipe pixels. Whenever a list item, table row, sidebar item, notification, menu entry, or radio/checkbox option card has one primary destination or toggle, make the **entire row** interactive.

### Web Pattern: Real Link + Stretched Pseudo-Element

Prefer a semantic `<a href>` inside the row (not a `<div onclick>`), so **Cmd/Ctrl-click**, **middle-click**, **right-click → Open in new tab**, and **URL hover preview** all work natively:

```css
.row {
  position: relative;
  display: grid;
  align-items: center;
  cursor: pointer;
}

.row-primary-link::after {
  content: "";
  position: absolute;
  inset: 0;
}

/* Isolate secondary interactive controls above the stretched overlay */
.row-action,
.row input[type="checkbox"],
.row a:not(.row-primary-link) {
  position: relative;
  z-index: 1;
}

.row:hover {
  background: var(--surface-hover);
}

/* Show focus ring cleanly around the whole row */
.row:has(.row-primary-link:focus-visible) {
  outline: 2px solid var(--focus-ring);
  outline-offset: -2px;
}
```

### Edge Cases to Handle
- **Text selection in data rows**: If a row holds copyable IDs, emails, or hashes and uses JS navigation instead of a pure link, ignore the click when `window.getSelection()?.toString().length > 0`.
- **No nested interactive elements**: Never put a `<button>` or secondary `<a>` *inside* an `<a>`. Keep them as siblings lifted with `z-index: 1`.
- **Option cards (radio/checkbox)**: Wrap the entire card in `<label>` so tapping anywhere toggles the input.
- **Mobile**: Keep the full row tappable (`min-height: 48px`) and gate hover backgrounds behind `@media (hover: hover) and (pointer: fine)` (see [mobile-and-responsive.md](./mobile-and-responsive.md#4-touch-vs-pointer-adaptation)).

---

## 2. Never Nest Modals

**Strict invariant: at most one modal layer open at a time.** Opening a dialog on top of another dialog breaks backdrop hierarchy, traps focus unpredictably, confuses `Escape`, and signals an overloaded workflow.

### Overlay Escalation Ladder

Pick the lightest mechanism that solves the task:

| Mechanism | Use When | Never Use For |
| :--- | :--- | :--- |
| **Inline edit / disclosure** | Changing a title, expanding details, revealing 2–3 extra options | Multi-field complex forms |
| **Tooltip** | Short non-interactive hint or icon label on hover/focus | Essential instructions, links, buttons, touch-only critical info |
| **Popover / Popconfirm** | Anchored lightweight picker, filter, or single-row delete confirmation | Long forms or multi-step flows |
| **Drawer / Side Sheet / Bottom Sheet** | Inspecting/editing a record while keeping list/parent context visible | Blocking destructive confirmations |
| **Single Modal** | Short focused decision, blocking confirmation, or quick 1–4 field creation | Deep workflows, tables, or launching another modal |
| **Dedicated Route / Page** | Multi-step setup, rich editors, shareable deep links, or anything that would spawn sub-modals | Trivial toggles or 1-field prompts |

### How to Eliminate Existing Nested Modals
- **Replace modal-inside-modal with an in-place step**: Transition content inside the single modal with a `Back` control (`Edit rule` → `Confirm delete`).
- **Promote the parent to a drawer or page**: A detail drawer can trigger one lightweight inline `Popconfirm` or single confirmation modal without modal stacking.
- **Use inline pickers**: Replace "open modal to select user" inside a modal with a searchable inline combobox/popover anchored inside the form flow.

---

## 3. Forms & Validation

- **Visible labels always**: Place labels above inputs (`4px–6px` gap). Placeholders disappear while typing and are never substitutes for labels.
- **Mark the rarer state**: If 8 of 9 fields are required, mark the 1 optional field `(optional)` instead of plastering red asterisks everywhere.
- **Validate on `blur`, clear on `input`**: Don't shout red errors on the user's first keystroke. Show validation feedback after leaving the field (or on submit); once an error is visible, re-validate live on `input` so the error disappears the instant it's fixed.
- **Submit error hygiene**: Keep the user's typed data intact, show a plain summary if needed, and move focus to the first invalid field. Don't silently disable the submit button with zero explanation—either keep it clickable to reveal inline errors or state the missing condition beside it.
- **Input ergonomics**: Match `type`, `inputmode`, `autocomplete`, and `enterkeyhint` (`search`, `next`, `done`) to the data. Support `Cmd/Ctrl + Enter` in multi-line textareas when submission is frequent.

### Destructive Confirmation Ladder

| Blast Radius | Pattern | Example |
| :--- | :--- | :--- |
| **Low / Reversible** | Act immediately + `Undo` toast (`5s–8s`) | Archive email, remove tag |
| **Medium (single item)** | Inline `Popconfirm` anchored at the button | Delete one row or draft |
| **High (bulk / irreversible)** | Single blocking `Modal` naming exact impact (`Delete 14 invoices?`) | Bulk delete, revoke API key |
| **Catastrophic (account / prod)** | Blocking `Modal` + type exact resource name to confirm | Delete workspace, drop database |

---

## 4. Motion & Tactile Feedback

Motion confirms causality and preserves spatial orientation—it is not decoration:

- **Immediate press feedback**: Change background/border or subtle `transform: scale(0.98)` immediately on press so controls never feel dead.
- **User-triggered over ambient motion**: Favor motion that answers direct user actions (opening, expanding, confirming) to show what changed. Avoid scattered scroll-triggered fade-and-slide-up entrances on every section and hover lift transitions on non-interactive static cards; reserve non-user-triggered motion for at most one deliberate moment if justified.
- **Duration bounds**: `100ms–200ms` for hovers, switches, and focus states; `200ms–300ms` for drawers, sheets, and modals. **Exits are ~25% faster than entrances** so closing never feels sluggish.
- **GPU-composited properties only**: Animate `transform` and `opacity`. Avoid animating `height`, `width`, `top`, `left`, or `margin` in hot paths.
- **Ease naturally**: Ease-out for entering elements (`cubic-bezier(0.22, 1, 0.36, 1)` or platform spring), ease-in for exiting elements. Never bounce utilitarian controls.
- **Reduced motion is mandatory**:
  ```css
  @media (prefers-reduced-motion: reduce) {
    *, *::before, *::after {
      animation-duration: 0.01ms !important;
      animation-iteration-count: 1 !important;
      transition-duration: 0.01ms !important;
      scroll-behavior: auto !important;
    }
  }
  ```
