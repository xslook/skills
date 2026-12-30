---
name: dashboard-design
description: >-
  Zero-dependency vanilla CSS/JS dashboard design system (shadcn/ui style) with semantic tokens, dark mode, 24-column layouts, and 72 UI component specs.
  Use when building, refactoring, or auditing dashboards with the vanilla CSS/JS component kit; for generic cross-platform UI design principles use ui-design, and for Go/Rust server-rendered kits use web-dashboard. Not for marketing pages.
---

# Dashboard Design System

A zero-dependency, shadcn/ui-inspired design system and component specification for dashboards, admin consoles, and internal tools built with vanilla CSS custom properties and JavaScript.

## Workflow

1. **Pick page archetype & density**: Choose a layout from [page-templates.md](./references/layout/page-templates.md) (Workbench, Form, List/Table, Detail, Result, Exception) and density from [visual-hierarchy.md](./references/layout/visual-hierarchy.md) (**Compact** `32px`/`36px`, **Default** `36px`/`48px`, **Loose** `40px`/`56px`).
2. **Load token foundation**: Start from [theme.css](./templates/shadcn/theme.css), [components.css](./templates/shadcn/components.css), and [theme.js](./templates/shadcn/theme.js) (see [design-tokens.md](./references/theme/design-tokens.md) and [style-guide.md](./templates/shadcn/style-guide.md)).
3. **Pull component specs on demand**: Check [component-decision-tree.md](./references/component-decision-tree.md) when choosing between similar controls, [overview.md](./references/components/overview.md) for the catalog and 8-state contract, then read only needed specs under `references/components/<category>/<component>.md`.

## Key Rules & Pre-Delivery Checks

- **System fonts only**: Use `--font-sans` and `--font-mono`; no Google Fonts, Adobe Fonts, or external font CDNs.
- **Typography & hierarchy**: Use the dense small-end scale (`11px`–`14px`), size-tuned line heights and tracking (never pair `line-height: 1` with `overflow: hidden`), proximity spacing over repetitive row dividers (more space above headings than below), `45ch`–`65ch` prose measure with `text-wrap: balance`/`pretty` (no `text-align: justify`), and optically scaled inline monospace (`~0.9em`, `.code-inline`).
- **Vanilla CSS & semantic tokens**: No Tailwind, Bootstrap, or external CSS frameworks. Use `var(--*)` tokens rather than raw hex/RGB literals in component CSS or markup.
- **Grid & control heights**: Align spacing to the 4px/8px scale (`--spacing-1`..`--spacing-12`) and use standard control heights (`24px`, `32px`, `36px`, `40px`).
- **Dark mode elevation**: Use lighter surfaces (`--surface-0` canvas `#09090b` → `--surface-4` modal `#2a2a30`) rather than shadows alone, meeting WCAG 2.1 contrast (`4.5:1` text, `3:1` UI borders/large text).
- **Action hierarchy & overlays**: At most one `.btn-primary` per operational area (header, form footer, modal). Use `Popconfirm` for row deletes, `Drawer` for in-context inspection/editing, and single-level `Modal` (never stacked) for blocking confirmations.
- **Data hygiene**: Apply `font-variant-numeric: tabular-nums` and right-align numeric columns, currency, timestamps, and KPIs. Render missing values as muted `—` or `N/A` (never `null`/`undefined`/`NaN`) and mask PII by default.
- **Accessibility & overflow**: Preserve `:focus-visible` rings (`2px solid var(--ring)`), trap focus and handle `Escape` in modals/drawers (restoring focus on close), bind form errors with `aria-invalid`/`aria-describedby`, wrap tables in `.table-container`, and constrain single-column forms to `600px–640px`.

## Reference Router

| Need | Path |
| :--- | :--- |
| End-to-end dashboard blueprints | [references/workflows.md](./references/workflows.md) |
| Machine-readable token dictionary | [references/design.md](./references/design.md) |
| Customization, density, focus traps & perf | [references/best-practices.md](./references/best-practices.md) |
| Choosing between similar components | [references/component-decision-tree.md](./references/component-decision-tree.md) |
| Visual, layout & interaction pitfalls | [references/anti-patterns.md](./references/anti-patterns.md) |
| shadcn alignment & cross-platform tokens | [shadcn-theme.md](./references/shadcn-theme.md), [token-mapping-guide.md](./references/token-mapping-guide.md) |
| Values, principles, copy, data format, a11y | `references/specifications/` (`values`, `principles`, `copywriting`, `data-format`, `accessibility`) |
| Colors, typography, spacing, shadows, motion, dark mode | `references/theme/` |
| 24-column grid, hierarchy, page archetypes | `references/layout/` |
| 72 component specs & 8-state contract | [references/components/overview.md](./references/components/overview.md) (`general`, `layout`, `navigation`, `data-entry`, `data-display`, `feedback`, `other`) |
| Vanilla CSS/JS starter & boilerplate | `templates/shadcn/` (`theme.css`, `components.css`, `theme.js`, `style-guide.md`) |
