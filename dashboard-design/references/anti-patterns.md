# Design Anti-Patterns & Common Pitfalls

High-frequency design mistakes in enterprise dashboards and how to avoid them.

---

## 1. Visual & Styling Anti-Patterns

### ❌ Anti-Pattern 1: Loading Internet Fonts (Google Fonts / External CDNs)
- **Violation**: Importing fonts from `fonts.googleapis.com`, `fonts.gstatic.com`, Adobe Fonts, or external `@font-face` CDNs.
- **Rule**: **DO NOT use any internet fonts.** Use native OS system font stacks (`--font-sans` and `--font-mono`) exclusively to eliminate external network dependencies, prevent layout shift (FOIT/FOUT), and work in air-gapped environments.

### ❌ Anti-Pattern 2: Using Heavy CSS Frameworks (Tailwind CSS / Bootstrap)
- **Violation**: Pulling in Tailwind CSS (via CDN or build step), Bootstrap, Bulma, or bloated utility class strings in markup.
- **Rule**: **DO NOT use heavy CSS frameworks.** Use lightweight vanilla CSS powered by semantic CSS custom properties (`var(--*)`) and clean component classes ([`theme.css`](../templates/shadcn/theme.css) and [`components.css`](../templates/shadcn/components.css)).

### ❌ Anti-Pattern 3: Multiple Primary Buttons in One View
- **Violation**: Placing two or more solid primary buttons (`.btn-primary`) in the same modal footer, card header, or action toolbar.
- **Rule**: Single primary action rule. Only one `.btn-primary` button per operational area. Secondary actions must use `.btn-outline`, `.btn-secondary`, or `.btn-ghost`.

### ❌ Anti-Pattern 4: Removing Focus Rings (`outline: none`)
- **Violation**: Global CSS `*:focus { outline: none; }` without a `:focus-visible` replacement.
- **Rule**: Accessibility failure. Always provide a visible 2px focus outline (`outline: 2px solid var(--ring); outline-offset: 2px;`).

### ❌ Anti-Pattern 5: Arbitrary Off-Grid Pixel Values
- **Violation**: Hardcoding `padding: 7px`, `margin: 11px`, or `height: 35px`.
- **Rule**: Adhere to the `4px`/`8px` spatial grid (`--spacing-1` to `--spacing-12`), standard control heights (`24px`, `32px`, `36px`, `40px`), and the dense dashboard type scale (`11px`, `12px`, `13px`, `14px`, `16px`, `18px`, `20px`, `24px`, `30px`, `36px`).

### ❌ Anti-Pattern 6: Relying Only on Drop Shadows in Dark Mode
- **Violation**: Rendering dark cards (`#09090b`) on a dark canvas (`#09090b`) with only `box-shadow` to separate them.
- **Rule**: Drop shadows vanish against dark backgrounds. Differentiate elevation in dark mode using progressive surface lightening (`--surface-0: #09090b` canvas → `--surface-1: #121215` card → `--surface-2: #1c1c20` header/hover → `--surface-3: #242429` popover → `--surface-4: #2a2a30` modal) plus `1px solid var(--border)`.

### ❌ Anti-Pattern 7: Over-Styled Hierarchy & Untuned Display Type
- **Violation**: Pulling every styling lever (larger size + bold + bright color + border) on one element, leaving body `line-height: 1.5` and `0em` tracking on large headlines, or combining `line-height: 1` with `overflow: hidden` so descenders (`g`, `p`, `y`) clip.
- **Rule**: Use restraint with styling levers and apply size-tuned tokens (`--line-height-display: 1.1` and `--tracking-tight: -0.025em` for display text, `--tracking-caps: 0.08em` for uppercase micro labels, `--line-height-tight: 1.25` on clipped buttons/controls).

### ❌ Anti-Pattern 8: Divider Spam in Settings & Stacked Lists
- **Violation**: Inserting a `1px` horizontal divider after every row in settings panels, detail cards, or stacked lists.
- **Rule**: Use proximity spacing instead—keep related items close (`4px` between label and description) and leave wider gaps between groups (`24px`). Reserve hairlines for dense data table rows and major region boundaries.

---

## 2. Layout Anti-Patterns

### ❌ Anti-Pattern 9: Unconstrained Full-Width Forms
- **Violation**: Stretching single-column input forms across `1440px` or `1920px` monitors.
- **Rule**: Enforce `max-width: 600px` to `640px` for single-column forms, or organize large forms into multi-column card sections on the 24-column grid.

### ❌ Anti-Pattern 10: Unconstrained Prose & Justified Narrow Columns
- **Violation**: Letting descriptions, alerts, or help copy stretch beyond `65ch` across wide monitors, or setting `text-align: justify` inside narrow UI containers.
- **Rule**: Constrain readable prose with `max-width: var(--measure-prose)` (`65ch`, or `.text-prose`), keep UI prose left-aligned to avoid word-spacing rivers, and use `text-wrap: balance` on headings and `text-wrap: pretty` on body copy.

### ❌ Anti-Pattern 11: Unpaginated Large Data Tables
- **Violation**: Rendering thousands of table rows directly into the DOM without pagination or virtualization.
- **Rule**: Keep DOM node count below `1,500`. Use pagination (`10` / `20` / `50` rows per page) or virtualized viewport rendering ([`Listy`](./components/data-display/listy.md)) for datasets exceeding `100` rows.

### ❌ Anti-Pattern 12: Proportional Numerals in Data Columns
- **Violation**: Rendering currency, latency metrics, or counters in standard proportional glyphs where `1` is narrower than `8`.
- **Rule**: Always apply `font-variant-numeric: tabular-nums` and `text-align: right` to numeric columns and live KPI metrics.

---

## 3. Interaction Anti-Patterns

### ❌ Anti-Pattern 13: Modal Dialog Stacking
- **Violation**: Opening a second modal dialog on top of an already open modal dialog.
- **Rule**: Never exceed one modal layer. Use a slide-over [`Drawer`](./components/feedback/drawer.md) for parent context or an inline [`Popconfirm`](./components/feedback/popconfirm.md) for lightweight confirmations.

### ❌ Anti-Pattern 14: Premature Input Validation
- **Violation**: Flashing red error borders and messages on the very first keystroke while the user is still typing.
- **Rule**: Trigger format validation on `blur` (`change`). Only re-validate on every `input` keystroke *after* an error has already been displayed for that field so the error clears immediately once fixed.

### ❌ Anti-Pattern 15: Unconfirmed Destructive Actions
- **Violation**: Executing record deletions or cluster resets immediately upon a single click.
- **Rule**: Attach an inline [`Popconfirm`](./components/feedback/popconfirm.md) for single-row deletions, and require a blocking [`Modal`](./components/feedback/modal.md) (with resource-name typing confirmation for high-blast-radius actions) for bulk or irreversible deletions.
