# Plain Copy & Accessibility

Clear words and solid accessibility aren't post-launch polish—they make the interface faster and safer for everyone.

---

## 1. Write Plain Copy

Say the smallest accurate thing in everyday words.

| Avoid (Fluff / Jargon) | Use Instead (Plain / Direct) |
| :--- | :--- |
| *"Welcome back! Here you can easily view and manage all of your team's projects."* | *(Delete the subtitle—the heading `Projects` is enough)* |
| *"Submit"*, *"OK"*, *"Yes"* | *"Save changes"*, *"Create key"*, *"Delete project"* |
| *"Error 504: Gateway Timeout (ETIMEDOUT)"* | *"Couldn't reach the server. Try again."* |
| *"Invalid input! You entered the wrong password."* | *"Incorrect password. Try again or reset your password."* |
| *"We support exporting CSV files for your convenience."* | *"Export CSV"* |
| *"No data available at the moment."* | *"No invoices yet"* + `Create invoice` |

### Copy Craft Rules
- **Verb + noun actions**: Tell the user exactly what happens on click.
- **Mirror trigger and destination**: If a button says `Invite member`, the opened modal or page heading says `Invite member`—not `Add user`.
- **End-to-end verb continuity**: Keep the same verb through the entire flow (`Publish` button → `Published` toast, `Archive` → `Archived`).
- **User mental model over system architecture**: Name controls by what users accomplish, not internal plumbing (`Notifications`, not `Webhook config` in end-user settings).
- **One term per concept**: Pick `Delete` *or* `Remove`, `Settings` *or* `Preferences`, `Workspace` *or* `Organization`, and stay consistent across the whole product.
- **Delete narrator filler**: Drop *"Click here to..."*, *"Please note that..."*, and subtitles that repeat the heading above them. Let each written element do one job.
- **Sentence case by default**: Write headings, buttons, tabs, and menu items in sentence case (`API keys`, `Payment methods`). It scans faster and avoids shouting.
- **Punctuation hygiene**: No trailing periods on titles, buttons, tabs, menu items, or single short labels. Use periods only for complete multi-sentence descriptions. Avoid exclamation marks (`!`).
- **Interface voice, no fake apologies**: Explain what failed and how to recover plainly—don't say *"Oops!"* or *"Sorry!"*. Log technical codes/IDs quietly behind a copyable `Details` disclosure when support genuinely needs them.
- **Human-readable timestamps**: Show relative time (`2m ago`, `Yesterday`) for recent activity and absolute dates (`Oct 12, 2026`) for older records; expose exact timestamp + timezone on hover/focus or detail view.

---

## 2. Accessibility Non-Negotiables

### Semantics Before ARIA
Use native elements first—they carry keyboard behavior, focus, and screen-reader roles for free:
- `<button type="button">` for actions (`type="submit"` inside forms), `<a href>` for navigation.
- `<label for="...">` visibly linked to every form control.
- Landmarks: `<header>`, `<nav>`, `<main>`, `<footer>`, and a single logical heading hierarchy (`h1` → `h2` → `h3` without skipping levels).
- Native `<dialog>` on web (with backdrop, `Escape`, focus management) or platform accessibility traits/roles on iOS/Android.
- Meaningful `alt` text on informative images; empty `alt=""` on purely decorative ones. Use `aria-label` on icon-only buttons (`aria-label="Close dialog"`).

### Focus & Keyboard Navigation
- **Never remove focus rings without replacing them**:
  ```css
  :focus-visible {
    outline: 2px solid var(--focus-ring);
    outline-offset: 2px;
  }
  ```
- **Focus Not Obscured (WCAG 2.2)**: Ensure sticky headers, bottom bars, and floating buttons never cover the currently focused element (`scroll-margin-top` / `scroll-margin-bottom`).
- **Predictable keyboard contracts**:
  - `Tab` / `Shift+Tab` moves in visual reading order.
  - `Enter` activates links and buttons; `Space` activates buttons and toggles checkboxes/switches.
  - `Escape` closes the topmost open menu, popover, drawer, or modal and **restores focus to the trigger element**.
  - Arrow keys navigate inside tabs, radio groups, dropdown menus, and segmented controls.
  - Trap focus inside open modals so Tab never escapes behind the backdrop.
- **Skip link**: On navigation-heavy web apps, include a visually hidden `Skip to main content` link revealed on focus.

### Forms & Live Regions
- Bind inline validation errors to their inputs with `aria-invalid="true"` and `aria-describedby="<error-id>"`.
- Announce async updates (saved confirmations, search result counts, non-critical toasts) via `aria-live="polite"`. Reserve `role="alert"` / `aria-live="assertive"` for urgent errors interrupting the user.

### Contrast, Motion & Zoom
- **Contrast (WCAG 2.1 AA)**: `4.5:1` for normal text, `3:1` for large text (`>=24px` regular or `>=18.66px` bold), UI control borders, meaningful icons, and focus indicators.
- **Non-color cues**: Never signal status, required fields, or chart categories by color alone—pair with text, shape, icon, or pattern.
- **Reduced motion**: Respect `prefers-reduced-motion: reduce` for transitions, skeletons, and auto-playing media.
- **200% zoom & text scaling**: Verify layouts reflow without clipped controls, overlapping labels, or horizontal page scrolling at 200% zoom.
