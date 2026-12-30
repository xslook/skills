# Mobile & Responsive Design

Never shrink a desktop layout onto a phone and call it responsive. Respect thumbs, safe areas, virtual keyboards, touch targets, and platform idioms.

---

## 1. Touch Targets & Ergonomics

- **Minimum tap target sizes**:
  - **iOS**: `44×44pt`
  - **Android**: `48×48dp`
  - **Mobile web**: `44×44px` minimum (`48×48px` preferred for primary controls)
- **Spacing between targets**: Keep at least `8px` between adjacent interactive controls so fat-finger taps don't trigger neighbors.
- **Expand hit area without bloating visuals**: A crisp `20px` icon button can stay visually compact by adding padding or a centered pseudo-element extending its tappable box to `44×44px`.
- **Full-row tap targets**: List items, settings toggles, and menu entries should span the full viewport width with generous vertical padding (`min-height: 48px`).

---

## 2. Thumb Zone & Navigation

- **Primary actions in reach**: Place core navigation and frequent actions in the lower third of the screen where a single thumb naturally rests. Keep rare or destructive actions higher up or inside an overflow menu.
- **Bottom tab bar (3–5 destinations)**: Use short 1-word labels paired with clear icons. Preserve scroll position and navigation stack independently per tab. Don't stuff 6+ items into a tab bar or hide core destinations behind a hamburger menu.
- **Sheets over desktop modals**: Prefer **bottom sheets** (visible grabber handle, swipe-to-dismiss, comfortable detents like half/full) instead of tiny centered popups or hover popovers.
- **Respect native gestures**: Support iOS swipe-back from the left edge, Android system back button/gesture, and pull-to-refresh on updatable feeds.

---

## 3. Viewports, Safe Areas & Virtual Keyboards

- **Dynamic viewport units**: Use `100dvh` or `100svh` instead of `100vh` on mobile web so collapsing browser toolbars don't clip bottom buttons or cause jumps.
- **Safe-area insets**: Account for notches, Dynamic Island, rounded corners, and home indicators (`viewport-fit=cover` + CSS `env()`):
  ```css
  .bottom-bar {
    padding-bottom: max(12px, env(safe-area-inset-bottom));
    padding-left: max(16px, env(safe-area-inset-left));
    padding-right: max(16px, env(safe-area-inset-right));
  }
  ```
- **Keyboard handling**: Ensure focused inputs and primary submit controls scroll clear of the virtual keyboard. Set accurate `inputmode` (`numeric`, `decimal`, `email`, `tel`, `search`), `autocomplete`, and `enterkeyhint` (`next`, `done`, `search`, `send`) to reduce typing friction.
- **Prevent accidental zoom on iOS web**: Keep text input `font-size >= 16px` (`1rem`) on mobile viewports so focusing an input doesn't force Safari to zoom in.

---

## 4. Touch vs. Pointer Adaptation

- **Never rely on hover-only controls**: Actions hidden behind `:hover` (e.g., row delete/edit buttons) are invisible or awkward on touch devices. Always expose an explicit `...` menu, swipe action, or detail-view button.
- **Guard hover styles** so mobile browsers don't leave sticky highlighted rows after a tap:
  ```css
  @media (hover: hover) and (pointer: fine) {
    .row:hover {
      background: var(--surface-hover);
    }
  }
  ```
- **Immediate touch feedback**: Provide a subtle pressed state (`:active`) on buttons and tappable rows since hover doesn't exist.

---

## 5. Responsive Data & Platform Respect

- **Wide tables on narrow screens**:
  - **Best for browsing**: Reflow rows into compact stacked list items showing the primary title, key figure (`tabular-nums`), and exception status—with full-row tap opening the complete record.
  - **Best for side-by-side comparison**: Keep tabular layout inside an `overflow-x: auto` wrapper with a subtle fade edge and sticky first identifier column.
- **Fluid breakpoints & container queries**: Base layout shifts on where content stops fitting cleanly—not just arbitrary device widths. Use CSS container queries for reusable cards and widgets embedded across narrow sidebars and wide canvases.
- **Text scaling resilience**: Support system font scaling (Dynamic Type / Android font scale / browser zoom up to `200%`). Allow wrapping inside rows and cards instead of locking fixed heights that clip scaled text.
- **Appearance respect**: Follow OS light/dark preference by default (`prefers-color-scheme`) while allowing manual override when appropriate.
