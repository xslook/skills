# Typography Specification

The typography system establishes a dense enterprise type scale anchored on a `14px` base body size (`--font-size-sm`) with finer small-end steps (`11px`, `12px`, `13px`, `14px`), size-tuned unitless line heights, optical tracking, and proximity-first hierarchy.

---

## 1. Font Family Cascade (System Fonts Only)

> **Non-Negotiable Rule**: **DO NOT use internet fonts** (such as Google Fonts, `fonts.googleapis.com`, Adobe Fonts, or external `@font-face` CDN imports). Rely exclusively on native OS system font stacks (`--font-sans` and `--font-mono`).

System fonts eliminate the core failure modes of web-font loading:
- **Zero FOIT/FOUT**: Text renders immediately at first paint without a flash of invisible or unstyled text.
- **Zero reflow / CLS**: There is no fallback-to-webfont swap to shift line breaks or push layout blocks vertically after load.
- **No unintended subset downloads**: Multilingual labels (e.g., `"Ελληνικά"` in a language switcher) never trigger extra script-subset network requests.

```css
/* Standard UI Sans-Serif Font Family */
--font-sans: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial,
  'Noto Sans', sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji';

/* Monospace & Code Font Family */
--font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, 'Liberation Mono', 'Courier New', monospace;
```

> **Self-Hosted Override Safeguards**: If a host application explicitly overrides the default stack with a self-hosted web font, minimize Cumulative Layout Shift (CLS) by matching fallback metrics in `@font-face` with `size-adjust` (plus `ascent-override` and `descent-override` where supported), subset files with `unicode-range` so unused scripts stay unloaded, and keep multilingual language-menu labels in a system font.

---

## 2. Type Scale, Size-Tuned Line Height & Tracking Matrix

Dense operational interfaces (tables, inspectors, toolbars, sidebars) need finer steps at the small end of the scale (`11px`–`14px`) than editorial CSS defaults. Leading and tracking are **size-tuned** rather than uniform:

- **Unitless `line-height`** scales proportionally with font size. Tighter leading keeps large display headlines cohesive, while looser leading helps the eye track back across multi-line body text.
- **Optical `letter-spacing` (tracking)** tightens slightly at large sizes (where even small inter-glyph gaps read loose) and opens up for small all-caps labels (which otherwise feel cramped).

| Semantic Role | CSS Token | Font Size | Line-Height Token | Line Height | Tracking Token | Typical Dashboard Usage |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Display LG** | `--font-size-4xl` | `36px` | `--line-height-display` | `1.1` (~`40px`) | `--tracking-tight` (`-0.025em`) | Hero KPI counters, `.heading-1` executive totals |
| **Headline LG (H1)** | `--font-size-3xl` | `30px` | `--line-height-tight` | `1.25` (~`38px`) | `--tracking-tight` (`-0.025em`) | Top-level page titles (`.heading-2`) |
| **Headline MD (H2)** | `--font-size-2xl` | `24px` | `--line-height-tight` | `1.25` (`30px`) | `--tracking-tight` (`-0.025em`) | `.heading-3`, `.stat-card-title` KPI metrics (`1.1` display) |
| **Headline SM (H3)** | `--font-size-xl` | `20px` | `--line-height-tight` | `1.25` (`25px`) | `--tracking-snug` (`-0.015em`) | `.heading-4`, `.card-title`, drawer titles |
| **Title LG (H4)** | `--font-size-lg` | `18px` | `--line-height-tight` | `1.25` (~`23px`) | `--tracking-snug` (`-0.015em`) | `.dialog-title`, modal headers |
| **Body LG / Sub-header** | `--font-size-base` | `16px` | `--line-height-normal` | `1.5` (`24px`) | `--tracking-snug` / `0em` | `.dashboard-title`, sub-card group titles, large (`lg`) controls |
| **Body MD (Default Base)** | `--font-size-sm` | **`14px`** | `--line-height-normal` | **`1.5` (`21px`)** | `--tracking-normal` (`0em`) | **Default UI text**: tables, inputs, buttons, descriptions |
| **Compact / Inline Code** | `--font-size-compact` | `13px` | `--line-height-snug` | `1.35` (~`18px`) | `--tracking-normal` (`0em`) | Compact-density rows, dense toolbars, inline `--font-mono` (`0.9em`) |
| **Body SM / Caption** | `--font-size-xs` | `12px` | `--line-height-snug`–`normal` | `1.35`–`1.5` | `--tracking-normal` (`0em`) | Badges, helper hints, validation errors, timestamps |
| **Micro / Kicker** | `--font-size-2xs` | `11px` | `--line-height-snug` | `1.35` (~`15px`) | `--tracking-caps` (`0.08em`) | Uppercase sidebar group labels, `kbd` hints, micro metadata |

---

## 3. Hierarchy Levers, Proximity & Typographic Color

Clear hierarchy lets operators scan structure before reading a word. You build hierarchy with two levers:

1. **Styling**: size, weight, and color.
2. **Space**: indentation, position, and vertical spacing.

### Restraint Over Style Stacking
Do not pull every lever at once. Combining a larger size, bold weight, bright color, and extra border on the same element makes everything compete for attention so nothing stands out. In dense views, a sub-heading (`.section-heading`) can share the **exact same `14px` size** as body text and remain unmistakably a heading through weight and spacing alone.

### Heading Proximity
A heading must sit **closer to the content it introduces than to the section above it**. Reverse those margins and the heading visually attaches to the preceding paragraph.
- **Recommended ratio**: `20px`–`24px` (`--spacing-6`) above, `4px`–`8px` (`--spacing-1`–`--spacing-2`) below.
- Implemented in `.section-heading` (`margin: var(--spacing-6) 0 var(--spacing-1) 0;`).

### Spacing Over Repetitive Dividers
Use the **Principle of Proximity** instead of inserting a `1px` horizontal divider after every row in settings panels, detail cards, or stacked lists:
- Leave **less space within a group** (`4px` between a label and its description).
- Leave **more space between groups** (`24px` between distinct settings or form groups).
- Reserve `1px solid var(--border)` hairlines for dense tabular data rows and major structural region boundaries.

### Typographic Color (The Squint Test)
Squint at a screen until letters blur into patches of gray. Overall lightness/darkness (**typographic color**) is shaped not just by text color tokens (`--text-0`..`--text-3`), but also by stroke weight, tracking, and line height. Loosening `line-height` or lightening weight softens a dense block without reducing contrast below WCAG thresholds.

---

## 4. Measure (Line Length) & Paragraph Typesetting

- **Prose Measure (`45ch`–`65ch`)**: Wide lines make the eye lose its place returning to the left margin. Constrain readable text blocks—descriptions, alerts, help copy, release notes, and modal explanations—using `--measure-narrow` (`45ch`) to `--measure-prose` (`65ch`, see `.text-prose`). Reserve full container width for data tables, charts, maps, and multi-column grids.
- **Match Leading to Measure**: Wider prose columns benefit from slightly looser line height (`--line-height-relaxed: 1.625`) to help readers find the start of the next line.
- **Left-Align UI Prose (Avoid `text-align: justify`)**: Browsers break lines greedily (one line at a time). In narrow dashboard columns, `text-align: justify` stretches the remaining space into uneven gaps ("rivers") between words. Keep prose left-aligned.
- **Smart Line Wrapping**:
  - Apply `text-wrap: balance` to headings, card titles, dialog titles, and dashboard titles so multi-line headings divide into roughly equal lengths.
  - Apply `text-wrap: pretty` to body descriptions and alerts to reduce single-word trailing lines (**runts**).
- **Nonbreaking Spaces (`&nbsp;`) Over Manual `<br>`**: Use `&nbsp;` to keep tightly coupled pairs together across responsive widths (e.g., `24&nbsp;ms`, `12&nbsp;items`, `Tier&nbsp;1`) instead of hardcoding `<br>` breaks.
- **Descender Safety**: Strokes on `g`, `p`, `q`, and `y` dip below the baseline. **Never** combine `line-height: 1` with `overflow: hidden` on buttons, tabs, or clipped badges; use `line-height: var(--line-height-tight)` (`1.25`) or adequate vertical padding.

---

## 5. Font Weights, Perceived Size & Optical Calibration

### Weight Roles
- **Regular (`400` / `--font-weight-regular`)**: Default body text, table cell content, input values, secondary descriptions.
- **Medium (`500` / `--font-weight-medium`)**: Button labels, active navigation items, form field labels, table column headers.
- **SemiBold (`600` / `--font-weight-semibold`)**: Card titles, modal headers, section headings (H2–H4), status badges.
- **Bold (`700` / `--font-weight-bold`)**: Reserved strictly for hero KPI metrics (`.stat-card-title`) and top-level display headings (`.heading-1`). Avoid `700` on body text or table rows.
- *Variable fonts note*: On platforms whose system UI font exposes continuous weight axes, an intermediate weight such as `450` can sit between a slightly light `400` and a slightly heavy `500` for comfortable reading blocks.

### Em Square, x-Height & Inline Code Calibration
`font-size` measures the invisible **em square**, not the rendered letter height. Fonts with a larger **x-height** (the distance from baseline to the top of lowercase `x`) look noticeably bigger and darker at the same nominal `px` size.
- **Inline Monospace Downsizing**: Monospace glyphs are wider and visually heavier than proportional sans-serif text at the same `px` value. Use `.code-inline` (`font-size: 0.9em`, roughly `13px` beside `14px` body) so code tokens blend optically with surrounding prose.

### Glyph Disambiguation & Rendering
- **Check Small Labels**: When auditing a fallback or custom typeface at `11px`–`13px`, verify that capital `I`, lowercase `l`, and digit `1` are clearly distinguishable, `0` differs from `O`, and `rn` does not collide to read like `m`.
- **Anti-Aliasing on macOS**: `-webkit-font-smoothing: antialiased` (applied on `body` in `components.css`) disables subpixel font smoothing on macOS, slightly reducing perceived stroke weight—preventing text from looking bloated or fuzzy, particularly on dark surfaces.

---

## 6. Tabular Figures (`tabular-nums`) vs. Monospace

In all data tables, KPI metric cards, financial columns, timers, and pagination counters, apply:

```css
font-variant-numeric: tabular-nums;
```

- **Use `tabular-nums` (proportional font)** for aligned numbers, currencies, percentages, timestamps, and counters—digits share equal width so columns align vertically and live telemetry updates do not jitter, while surrounding text stays crisp and compact.
- **Use `--font-mono`** for code snippets, commit hashes, resource IDs, API keys, log lines, keyboard shortcuts, and semantic version strings where every character must align in a fixed grid.
