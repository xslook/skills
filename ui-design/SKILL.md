---
name: ui-design
description: >-
  Modern, restrained, framework-agnostic UI design principles and critique rules for web apps, mobile apps, dashboards, forms, settings, and content pages.
  Use when designing, building, refactoring, or reviewing any UI; for the vanilla CSS/JS 72-component dashboard kit use dashboard-design, and for Go/Rust server-rendered dashboards use web-dashboard.
argument-hint: "'design', 'review', 'refactor', or '<surface/component>'"
---

# UI Design

Generic, framework-agnostic craft standards for modern, quiet, accurate interfaces across web, mobile, dashboards, forms, settings, and content pages. Works with any stack (HTML/CSS, React, Vue, Svelte, SwiftUI, Jetpack Compose, Flutter).

## Core Principles

1. **Study real apps**: Ground decisions in shipped software (Linear, Stripe, Apple HIG, GitHub, Notion, Raycast, Vercel)—never concept shots or generic templates.
2. **No colored left borders**: Drop 3–4px accent stripes on cards/callouts, card-in-card nesting, rainbow KPI tiles, decorative icon boxes, and gradient headlines.
3. **Delete extra text**: Cut welcome banners, self-evident subtitles, and filler sentences. Every word must change what the user understands or does.
4. **Write plain copy**: Use active, everyday words and verb + noun labels (`Delete project`, `Save changes`). Match button text to destination titles; never expose raw error codes.
5. **Badges are for exceptions**: Render normal states as plain muted text or nothing. Reserve badges for anomalies (`Failed`, `Overdue`), counts, or explicit flags (`Beta`).
6. **Make the full row clickable**: Expand hit areas to the whole list item, table row, menu item, or option card. Preserve Cmd/Ctrl-click, text selection, and secondary controls.
7. **Never nest modals**: Enforce one overlay layer max. Escalate through inline → popover/popconfirm → drawer/sheet → single modal → dedicated page.
8. **No layout shift**: Reserve space with explicit dimensions/`aspect-ratio`, `tabular-nums`, `scrollbar-gutter: stable`, and hover/selected states that never alter box geometry.
9. **Use one skeleton**: Show one calm placeholder per loading region matching final height, delayed `150ms–250ms`—never a dozen jittering micro-bars.
10. **Accessibility & ergonomics**: One primary action per region, `44×44pt`/`48×48dp` touch targets, WCAG AA contrast (`4.5:1` text / `3:1` large text and UI controls), `:focus-visible`, keyboard navigation, and `prefers-reduced-motion`.
11. **Critique it, then delete more**: Before finishing, run a subtraction pass removing every wrapper, border, divider, badge, icon, and word that doesn't earn its space.

## Workflow

1. **Orient, ground & study real apps**: Identify the real product domain, audience, primary job, target platform(s), and 1–2 real-app references. For non-trivial screens, sketch a compact plan (4–6 core tokens, type roles, layout/alignment) and check it for generic defaults before building.
2. **Load matching references**: Read only the relevant files from the router below.
3. **Design & build all states**: Cover default, hover, focus-visible, active, disabled, loading, empty, error, and overflow states—not just the happy path.
4. **Critique, inspect & subtract**: Inspect rendered screenshots (desktop + mobile) when the environment supports it, run [critique-checklist.md](./references/critique-checklist.md), and cut unnecessary chrome and copy before delivering.

## Reference Router

| Load when | Path |
| :--- | :--- |
| Choosing real-app references, avoiding clutter/AI-slop, running subtraction | [references/principles-and-subtraction.md](./references/principles-and-subtraction.md) |
| Setting typography, color, dark mode, spacing, radii, shadows, or icons | [references/foundations.md](./references/foundations.md) |
| Designing page shells, settings, forms, marketing pages, or eliminating CLS | [references/layout-and-stability.md](./references/layout-and-stability.md) |
| Implementing clickable rows, overlays/modals, forms, validation, or motion | [references/interactions-and-overlays.md](./references/interactions-and-overlays.md) |
| Deciding on badges, skeletons, loading timing, empty/error states, or controls | [references/components-and-states.md](./references/components-and-states.md) |
| Building dashboards, KPI cards, data tables, charts, or filter bars | [references/dashboards-and-data.md](./references/dashboards-and-data.md) |
| Designing mobile, touch, responsive layouts, bottom sheets, or safe areas | [references/mobile-and-responsive.md](./references/mobile-and-responsive.md) |
| Writing UI copy, error messages, keyboard support, ARIA, or contrast checks | [references/copy-and-accessibility.md](./references/copy-and-accessibility.md) |
| Auditing or polishing a finished screen before delivery | [references/critique-checklist.md](./references/critique-checklist.md) |
