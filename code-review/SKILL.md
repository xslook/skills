---
name: code-review
description: High-signal code reviews for PRs, diffs, staged changes, files, or modules covering correctness, security, simplicity, performance, testing, and ecosystem pitfalls. Use when reviewing code or auditing changes before merge.
---

# Code Review

Catch real defects, security hazards, reliability bugs, and unnecessary complexity without burying the author in style trivia or speculative advice.

## Principles

- **Read-only first**: Don't edit files, stage/commit, or run mutating commands during a review. Apply fixes only if asked.
- **Evidence over speculation**: Back every finding with exact file paths, lines/symbols, and the concrete failure mechanism. Put concerns depending on unseen context under **Open Questions**.
- **High signal, low noise**: Skip formatter/linter trivia (unless it causes a bug) and speculative abstractions. Critique code, not the author; note genuinely strong choices briefly.
- **Proportional depth**: Match depth and length to diff size and risk.

## Workflow

### 1. Gather Scope & Context
- **Incremental review (PR / diff / branch / staged)**: Run read-only git commands (`git status --short`, `git diff --stat`, targeted `git diff`, `git log -n 5 --oneline`). Focus on changed code; tag incidental issues `[Pre-existing]` only when relevant or critical.
- **Module / file audit**: Map entrypoints, public contracts, data flow, state ownership, external I/O, config, and tests before reading line-by-line.
- Never judge diff hunks in isolation: read enclosing functions, callers/callees, shared contracts (types, schemas, migrations), tests, and note trust boundaries, state mutations, and external I/O.

### 2. Load Matching References Only
Decide from the signals above and skip non-matching files (load all only for a full-module/security audit):

| Reference | Load when | Skip when |
| :--- | :--- | :--- |
| [correctness-and-robustness.md](./references/correctness-and-robustness.md) | Business logic, state changes, error paths, retries, concurrency, resource lifecycles, API/schema changes | Docs, copy, or formatting only |
| [security.md](./references/security.md) | Authn/authz, multi-tenant data, untrusted input, query/shell/HTML sinks, paths, outbound requests, crypto, secrets, deps, IAM | Pure internal logic, no trust boundary/sinks |
| [simplicity-and-maintainability.md](./references/simplicity-and-maintainability.md) | New abstractions, refactors, public APIs, complex control flow, multi-file changes, module audits | Tiny localized fixes or config tweaks |
| [performance-and-scalability.md](./references/performance-and-scalability.md) | Unbounded loops, DB queries/indexes, RPC/network I/O, caching, streams, memory-heavy/hot paths, UI rendering | Cold paths, static config, tiny bounded sets |
| [testing-and-observability.md](./references/testing-and-observability.md) | Behavior changes, bug fixes, test suites, logging/metrics, rollouts/migrations/flags | Non-behavioral cleanup |
| [ecosystem-pitfalls.md](./references/ecosystem-pitfalls.md) | Non-obvious stack semantics—read only matching section: Backend/DB (§1), Frontend/UI (§2), Systems/Concurrency (§3), Infra/CI (§4) | Pure domain/algorithmic code |

### 3. Severity & Verdict
Tag each finding with a severity and pillar (`Correctness`, `Robustness`, `Security`, `Simplicity`, `Maintainability`, `Performance`, `Testing`, `Observability`, `Compatibility`):

- **Blocker**: Exploitable vulnerability, data loss/corruption, crash/race/deadlock, broken requirement, unsafe breaking migration.
- **Major**: Realistic edge-case bug, swallowed/broken error handling, serious bottleneck (e.g. unbounded N+1), major structural flaw, missing tests on high-risk logic.
- **Minor**: Clarity/simplicity improvement, awkward API, minor edge-case/test/observability gap.
- **Nit**: Optional polish (keep to a few high-value items).
- **Question**: Ambiguous intent or unverified dependency outside visible code.

Verdicts: **`Request Changes`** (any Blocker or unresolved Major), **`Approve with Minor Comments`** (only Minor/Nit/non-blocking Question), **`Approve`** (clean or optional Nits), **`Needs Discussion`** (unclear direction or blocking Questions).

### 4. Sanity Check & Render
Confirm cited paths/lines were directly inspected, upstream checks don't already prevent each claimed bug, every Blocker/Major includes concrete impact and a fix, and no repo files were modified.

Format using [review-report-template.md](./resources/review-report-template.md): Variant A (PR/Diff), Variant B (Module Audit), or Variant C (Compact, < ~30 LOC). Include a **Verification Scope** note stating what was *not* executed (tests, typecheck, runtime). Offer to apply selected fixes.
