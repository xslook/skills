---
name: architecture
description: Design deep modules and distributed systems, audit technical debt or deepening opportunities, and maintain CONTEXT.md domain language and ADRs. Use when designing/redesigning modules or services, reviewing architecture, prioritizing tech debt, comparing interface alternatives, or recording decisions.
argument-hint: "<module>, 'system <name>', 'scan', 'tech-debt', or 'adr <decision>'"
---

# Architecture & Design

Route the request first, load only the matching reference(s), and orient against existing domain docs before proposing changes.

## Mode Router

| Trigger / Intent | Mode | Load |
|---|---|---|
| Module/package/API design or redesign | Module design | [DEEPENING.md](references/DEEPENING.md) (+ [DESIGN-IT-TWICE.md](references/DESIGN-IT-TWICE.md) for alternatives) |
| `system <name>`, service/platform design, scaling, NFRs | System design | [SYSTEM-DESIGN.md](references/SYSTEM-DESIGN.md) |
| `scan`, find shallow modules / refactoring candidates | Deepening review | [DEBT-AUDIT.md](references/DEBT-AUDIT.md) + [DEEPENING.md](references/DEEPENING.md) + [HTML-REPORT.md](references/HTML-REPORT.md) |
| `tech-debt`, prioritize debt, audit | Debt audit | [DEBT-AUDIT.md](references/DEBT-AUDIT.md) + [HTML-REPORT.md](references/HTML-REPORT.md) |
| `adr <decision>`, domain terms, `CONTEXT.md` | Domain & ADR upkeep | [CONTEXT-FORMAT.md](references/CONTEXT-FORMAT.md) / [ADR-FORMAT.md](references/ADR-FORMAT.md) |

Infer the mode from wording; ask only if two modes are equally plausible.

## Shared Defaults

1. **Read context first**: Load `CONTEXT.md` / `CONTEXT-MAP.md` and skim `docs/adr/` if present. Use the repo's canonical domain terms and respect accepted ADRs.
2. **Ground claims in code**: Back every finding, bottleneck, or candidate with concrete file paths (and line ranges where useful).
3. **Propose before changing**: Present designs, refactors, test deletions, and ADR/CONTEXT writes for approval before editing. (Drafting an ADR inline is fine.)
4. **Preserve ADR history**: Never edit an accepted ADR's decision; write a new ADR and mark the old one `superseded by ADR-NNNN`.

## Bundled Resources

| Path | Purpose |
|---|---|
| [references/DEEPENING.md](references/DEEPENING.md) | Deep module vocabulary, principles, dependency categories, seam discipline, migration sequence |
| [references/DESIGN-IT-TWICE.md](references/DESIGN-IT-TWICE.md) | Parallel interface-alternative exploration |
| [references/SYSTEM-DESIGN.md](references/SYSTEM-DESIGN.md) | Requirements, estimates, architecture, resilience, trade-offs, output template |
| [references/DEBT-AUDIT.md](references/DEBT-AUDIT.md) | Debt categories, `(Impact + Risk) × (6 - Effort)` scoring, audit workflow |
| [references/HTML-REPORT.md](references/HTML-REPORT.md) | HTML report layout, diagram patterns, and tone |
| [references/CONTEXT-FORMAT.md](references/CONTEXT-FORMAT.md) | Creating/updating `CONTEXT.md` and `CONTEXT-MAP.md` |
| [references/ADR-FORMAT.md](references/ADR-FORMAT.md) | Criteria and format for `docs/adr/NNNN-<slug>.md` |
| [assets/report-template.html](assets/report-template.html) | HTML report scaffold (uses Tailwind/Mermaid CDNs) |
| [scripts/hotspots.sh](scripts/hotspots.sh) | Read-only churn & co-change coupling script (`bash` + `git`) |
