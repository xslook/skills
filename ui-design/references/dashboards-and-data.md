# Dashboards & Data

Dashboards exist to support decisions, not decorate a screen. Lead with signal, strip vanity widgets, and keep dense tables effortlessly scannable.

---

## 1. Signal-First Structure

Organize dashboards top-down by decision urgency:

1. **Summary strip (3–5 metrics max)**: Core health or outcome numbers answering *"Is anything wrong or changing?"*
2. **Primary trend (1–2 charts)**: Time-series or key breakdown answering *"Why did it move?"*
3. **Actionable list / table**: Records needing review or action answering *"What do I inspect next?"*

- **Delete vanity metrics**: If a metric never triggers a decision or investigation, remove it.
- **No colored left borders or rainbow KPI cards**: Keep cards neutral and calm; use semantic color only when a delta or status genuinely signals risk or improvement.

---

## 2. KPI & Metric Cards

Every KPI card needs only 3–4 facts—delete the rest:

- **Short plain label**: `Monthly revenue`, `Error rate`, `Open incidents` (no redundant icons beside self-explanatory labels).
- **Primary value**: Prominent size with `font-variant-numeric: tabular-nums` and consistent precision (`$42,810`, `0.18%`, `3`).
- **Comparison context**: Concise baseline (`+8.4% vs. prior 30d`, `p95 · last 1h`). Clarify whether an increase is good or bad when ambiguous (e.g., lower latency or fewer errors is good—don't blindly color every `+` green).
- **Optional sparkline**: Subtle monochrome line only when shape adds insight beyond the delta.

Keep KPI grids aligned on uniform height and numeric baseline.

---

## 3. Data Tables

- **Alignment**: Left-align text, names, and status descriptions. **Right-align** numbers, currency, percentages, counts, and durations—always paired with `font-variant-numeric: tabular-nums`.
- **Full-row clickable**: Make each row open its record using the stretched-link pattern (see [interactions-and-overlays.md](./interactions-and-overlays.md#1-make-the-full-row-clickable)). Keep row checkboxes, overflow `...` menus, and inline copy buttons isolated above the link layer.
- **Exception-only status**: Don't paint green `Active` pills down 40 healthy rows. Show muted plain text for default states and quiet badges only for exceptions (`Failed`, `Overdue`, `Pending review`).
- **Missing data hygiene**: Render missing/unknown values as muted `—` (or `N/A` when semantically required)—never `null`, `undefined`, `NaN`, or misleading `0`.
- **Column restraint**: Show the 5–7 columns needed to scan and decide. Move rare metadata into the detail view or an optional column picker.
- **Horizontal overflow**: Wrap tables in an `overflow-x: auto` container with a subtle edge indicator when scrolled. Pin the primary identifier column only when users actually compare far-right columns against it.
- **Sticky header**: Keep column headers sticky during long vertical scans with an opaque/blurred background matching the surface.
- **Scale safely**: Paginate (`20` / `50` per page) or virtualize when rendering more than ~`100` rows. Sync search, sort, filters, and page number to the URL query string.

---

## 4. Charts & Visualization

- **Start bar charts at zero**: Truncating a bar axis distorts visual proportions. Line charts may use a tighter domain *only* when clearly labeled on the axis.
- **Direct labels over distant legends**: Label 1–3 series directly at line ends or on bars when space allows so readers don't ping-pong to a corner legend.
- **Quiet chrome**: Use faint `1px` horizontal gridlines, clean sparse axis ticks, and rounded human-readable numbers (`1.2k`, `$40k`). Drop 3D effects, heavy borders, and unnecessary gradient area fills.
- **Color discipline**: Highlight the primary/focal series with one accent color and keep reference or secondary series in neutral grays. For multi-series comparisons, use a distinct colorblind-safe palette paired with dashed/solid lines or markers.
- **Exact tooltips**: On hover/focus, show the formatted value, unit, and exact timestamp/category without clipping at viewport edges.
- **Fixed container height**: Always give chart wrappers an explicit height or `aspect-ratio` so lazy chart rendering never causes layout shift (zero CLS). Include a clear non-chart summary or accessible table fallback for critical metrics.

---

## 5. Search, Filters & Bulk Actions

- **Progressive filter bar**: Keep **search + 2–4 high-frequency filters** visible in one clean row. Put rare filters inside an expandable popover or drawer labeled `Filters`.
- **Clear active state**: Display active filters concisely with a single `Clear all` button when any filter is applied.
- **Debounced search**: Debounce live remote search (`200ms–300ms`), preserve focus, and cancel stale in-flight requests so older responses never overwrite newer ones.
- **Contextual bulk actions**: Hide bulk action bars when zero rows are selected. When `>=1` row is checked, show a calm inline or floating bar stating the exact count (`3 selected`) plus permitted actions and `Clear`.
- **Date range sanity**: Provide sensible presets (`24h`, `7d`, `30d`, `90d`, `Custom`) and state timezone explicitly when ambiguity matters (`UTC` vs. local).
