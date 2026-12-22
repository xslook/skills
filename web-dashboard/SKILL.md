---
name: web-dashboard
description: >-
  Build, update, migrate, or optimize shadcn/ui-style admin dashboards for Go (html/template) or Rust (Askama) services with OKLCH tokens, vanilla ES modules/Custom Elements, embedded assets, and zero Node.js at deployment.
argument-hint: "'create', 'update', 'rewrite', 'improve', or 'optimize'"
---

# Web Dashboard (Go / Rust, Zero Node.js)

Server-rendered `shadcn/ui` `dashboard-01` starter and engineering standards for Go and Rust services—compiled into a single binary with zero Node.js/npm/JS build pipeline at deployment.

## Architecture & Standards

- **Zero JS build runtime**: Use native HTML5, CSS (`@layer`, OKLCH, container queries, `:has()`, `<dialog>`), vanilla ES modules, and Custom Elements—no Node.js, Vite, Tailwind CLI, React, or Vue in deployment. Assets embed via `//go:embed` or `rust-embed`.
- **Server-owned state & routing**: Server-render initial pages (`html/template` or `Askama`) with the URL query string (`?q=...&status=...&sort=...&page=2`) as the source of truth for filters, sorting, and pagination.
- **Fragment swaps**: Use `core/swap.js` sending `X-Fragment: <id>` so the server returns only that template partial and swaps it in place.
- **OKLCH tokens & dark mode**: Use semantic `var(--*)` OKLCH tokens instead of hardcoded `#hex`/`rgb()`/`hsl()` values (supersedes `go-spec`'s legacy HSL tokens). Set `class="dark"` server-side from the `theme` cookie to prevent flash.
- **Strict CSP & safe DOM**: Nonce inline scripts; avoid inline event handlers (`onclick=`, `onsubmit=`) in favor of delegated `data-action` or Custom Elements. Never pass untrusted strings to `innerHTML`—use `textContent` or `swap.js`.
- **Lazy charts**: Chart.js is vendored and loaded only by `<chart-card>` on pages with charts—never globally.
- **Verify**: Run `./scripts/audit.sh <target_folder>` (checks zero inline handlers, zero Node artifacts, and token compliance) and confirm it exits `0`.

## Operation Router

| Operation | Scope | Reference |
| :--- | :--- | :--- |
| `create` | Scaffold a new Go or Rust dashboard | [SOP: Create](./references/workflows.md#1-sop-create-new-dashboard-from-scratch) |
| `update` | Add a page, table, card, dialog, or form | [SOP: Update](./references/workflows.md#2-sop-update-adding-new-features-or-components) |
| `rewrite` | Migrate a React/Vue/Tailwind SPA to server templates | [SOP: Rewrite](./references/workflows.md#3-sop-rewrite-migrating-from-reactvuetailwind-to-native-web) |
| `improve` | Fix UX, a11y, dark-mode FOUC, loading/empty states | [SOP: Improve](./references/workflows.md#4-sop-improve-ux--visual-polish-audit) |
| `optimize` | Tune bundles, lazy charts, CLS, ETags | [SOP: Optimize](./references/workflows.md#5-sop-optimize-performance--delivery-tuning) |

## References, Templates & Tooling

| Topic | Path |
| :--- | :--- |
| Architecture, directory layout & fragment protocol | [references/architecture.md](./references/architecture.md) |
| OKLCH tokens & theming | [references/design_tokens_and_theming.md](./references/design_tokens_and_theming.md) |
| Shell, sidebar & layout | [references/layout_shell.md](./references/layout_shell.md) |
| Component catalog & contracts (`<app-sidebar>`, `<dialog>`, sheets, KPIs) | [references/components.md](./references/components.md) |
| Data tables, sorting, pagination & bulk selection | [references/data_tables.md](./references/data_tables.md) |
| `<chart-card>` & Chart.js | [references/charts.md](./references/charts.md) |
| Client interactivity, `swap.js`, `Toast` | [references/interactivity.md](./references/interactivity.md) |
| Go (`html/template`) / Rust (Axum + Askama) | [backend_go.md](./references/backend_go.md), [backend_rust.md](./references/backend_rust.md) |
| Accessibility, UX & performance budgets | [accessibility_and_ux.md](./references/accessibility_and_ux.md), [performance_and_delivery.md](./references/performance_and_delivery.md) |
| Static asset kit & reference markup | `templates/static/`, `templates/markup/dashboard.html`, `templates/markup/components.html` |
| Scripts | `scripts/vendor_chartjs.sh` (SHA-256 verified Chart.js), `scripts/audit.sh` |
