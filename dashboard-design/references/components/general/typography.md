# Typography

> Category: **General**  
> Identifier: `typography`  
> Definition: Text, headings, paragraphs, and interactive strings with editing and copying.

---

## 1. Overview & Intent

### When to Use
Use for structured text presentation, collapsible multiline paragraphs, copyable strings, and inline editable text.

### When NOT to Use
Do not use for form inputs; use Input or Textarea instead. Consult the [Component Decision Tree](../../component-decision-tree.md) for alternatives.

---

## 2. Component Anatomy & Semantic Slots

```text
Typography Structural Hierarchy:
├── Root: HTML text node or heading.
├── CopyBtn: Inline copy action button.
├── EditBtn: Inline edit action button.
```

---

## 3. Variants & Types

- **Title**: H1–H5 headings
- **Text**: Regular, secondary, success, warning, danger, disabled
- **Paragraph**: Multi-line body with ellipsis
- **Copyable**: One-click copy with tooltip
- **Editable**: In-place text editing

---

## 4. Sizes & Spatial Metrics

| Component / Element | Dimensions / Typography | Spacing / Wrapping | Target Context |
| :--- | :--- | :--- | :--- |
| **Headings (`.heading-1`–`.heading-4`)** | `36px` / `30px` / `24px` / `20px`, `font-weight: 600`–`700` | `line-height: 1.1`–`1.25`, `tracking: -0.025em` to `-0.015em`, `text-wrap: balance` | Page titles, section headers, card/modal headers |
| **Section Heading (`.section-heading`)** | `14px` (`--font-size-sm`), `font-weight: 600` | `margin: 24px 0 4px 0`, `line-height: 1.35`, `text-wrap: balance` | Sub-sections inside cards and settings panels |
| **Prose / Descriptions (`.text-prose`)** | `14px` (`--font-size-sm`), `font-weight: 400` | `max-width: 65ch`, `line-height: 1.5`, `text-wrap: pretty` | Card/dialog descriptions, alerts, release notes |
| **Compact / Micro (`.text-compact` / `.text-2xs`)** | `13px` / `11px`, `line-height: 1.35` | `tracking: 0.08em` when uppercase | Dense toolbars, compact rows, sidebar kickers, `kbd` hints |
| **Inline Code (`.code-inline`)** | `--font-mono`, `font-size: 0.9em` (~`13px` at `14px` body) | `padding: 2px 6px`, `--radius-sm`, `--muted` fill | Inline identifiers, CLI flags, API keys in prose |
| **Statistic Value (`.stat-card-title`)** | `24px` (`--font-size-2xl`), `font-weight: 700`, `tabular-nums` | `line-height: 1.1`, `tracking: -0.025em` | KPI metric counters and trend summaries |

---

## 5. Interaction & State Contract

- **Wrapping & Truncation**: Apply `text-wrap: balance` on multi-line headings/titles and `text-wrap: pretty` on body descriptions. Keep prose left-aligned (avoid `text-align: justify`) and reserve `overflow: hidden` ellipsis for single-line table cells and sidebar labels.
- **Descender Safety**: Never combine `line-height: 1` with `overflow: hidden` on interactive buttons, tabs, or clipped text elements; use `line-height: var(--line-height-tight)` (`1.25`) so `g`, `p`, `q`, and `y` strokes never clip.
- **Copyable & Editable States**: Inline copy/edit actions reveal subtle hover affordances (`color: var(--foreground)`), preserve `:focus-visible` (`2px solid var(--ring)`), show transient confirmation on copy, and support `Enter` (save) / `Escape` (cancel) in edit mode.

---

## 6. Design Tokens Specification

| CSS Custom Property | Light / Dark Value | Semantic Role |
| :--- | :--- | :--- |
| `--font-sans` / `--font-mono` | Native OS system font stacks | Zero-latency UI and monospace text (no external CDNs) |
| `--font-size-2xs` / `--font-size-compact` | `11px` / `13px` | Fine small-end dense UI scale steps and inline code |
| `--font-size-xs` .. `--font-size-4xl` | `12px` .. `36px` | Core modular type scale (`14px` `--font-size-sm` base) |
| `--line-height-display` / `--line-height-snug` / `--line-height-normal` | `1.1` / `1.35` / `1.5` | Size-tuned unitless leading tokens |
| `--tracking-tight` / `--tracking-snug` / `--tracking-caps` | `-0.025em` / `-0.015em` / `0.08em` | Optical letter-spacing by size and casing |
| `--measure-narrow` / `--measure-prose` | `45ch` / `65ch` | Maximum readable line lengths for body prose |
| `--text-0` .. `--text-3` | `#09090b`..`#d4d4d8` (`#fafafa`..`#52525b` dark) | Numerical text contrast hierarchy |

---

## 7. Do's, Don'ts & Accessibility

### Rules & Pitfalls
- ✅ **Do**: Apply `font-variant-numeric: tabular-nums` to numeric columns, KPIs, timers, and pagination counters.
- ✅ **Do**: Size headings with proximity (`20px–24px` above, `4px–8px` below), constrain prose to `45ch–65ch`, and opt-down inline monospace (`.code-inline`, `0.9em`) to match surrounding x-height.
- ✅ **Do**: Use `&nbsp;` to keep short value-unit pairs (`24&nbsp;ms`, `12&nbsp;items`) together instead of manual `<br>` breaks.
- ❌ **Don't**: Pull every styling lever (size + bold + color + border) simultaneously, apply `text-align: justify` to narrow UI columns, or clip descenders with `line-height: 1` + `overflow: hidden`.

### Accessibility (WCAG 2.1)
- **ARIA Role**: Semantic `h1`–`h6`, `p`, `code` (avoid `div` soup with fake heading styles)
- **Key Attributes**: Proper sequential heading levels (`aria-level="1-6"` only when non-heading elements must act as headings)
- **Keyboard Navigation**: Editable mode: `Enter` confirms edit, `Escape` cancels; Copyable button is keyboard-focusable with an accessible label.
- **Contrast Requirement**: Text must meet at least **4.5:1** contrast against backgrounds (**3:1** for large text ≥ `18px` bold or ≥ `24px` regular).
