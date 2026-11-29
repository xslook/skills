---
name: code-review
description: Conduct thorough, high-signal code reviews for pull requests, git diffs, staged changes, individual files, or full modules. Covers correctness, robustness, security, simplicity, maintainability, performance, testing, observability, and ecosystem-specific pitfalls. Use whenever the user asks to review code, audit a module or PR, check changes before merging, or evaluate code quality and security.
---

# Code Review

Deliver concise, evidence-backed, high-signal code reviews that catch real defects, security vulnerabilities, reliability hazards, and unnecessary complexity—without burying the author in style trivia or speculative advice.

## Core Principles & Guardrails

1. **Read-Only First**: Never edit source files, stage/commit changes, or run mutating commands during a review. Deliver the structured report first; apply fixes only if the user explicitly asks afterward (or explicitly requested auto-fixing upfront).
2. **Evidence Over Speculation**: Ground every finding in exact file paths, line numbers (or symbols), and code actually read. Trace the concrete failure mechanism or maintenance cost. If a concern depends on unseen callers, runtime configuration, or product intent, file it under **Open Questions** instead of asserting a bug.
3. **High Signal, Low Noise**: Do not duplicate automated formatters or linters unless a violation causes a real bug. Do not suggest speculative abstractions, extra layers, or premature micro-optimizations.
4. **Proportional Depth**: Match review depth and report length to change size and risk. Use the compact layout for tiny, low-risk diffs (< ~30 LOC) and the full template for substantive PRs or module audits.
5. **Direct, Constructive Tone**: Critique the code, never the author. Explain *why* an issue matters and *how* to fix it cleanly. Briefly highlight genuinely strong engineering choices.

---

## Workflow

### Step 1: Detect Mode & Gather Scope

Identify whether the request is an **Incremental Change Review** or a **Module / File Audit**.

#### Mode A — PR, Diff, Branch, or Staged Review
Use when reviewing uncommitted changes, a commit range, a PR, or a pasted diff.
- Gather read-only git context when inside a repository:
  - `git status --short`
  - `git diff --stat` (or `git diff <base>...HEAD --stat` / `git diff --cached --stat`)
  - `git diff` (targeted to the relevant scope)
  - `git log -n 5 --oneline` (to understand intent and commit history)
- Focus findings on code **introduced or modified** by the change. Only flag pre-existing issues when the change worsens them, relies on them unsafely, or sits directly beside a critical security/correctness hazard—and tag those findings `[Pre-existing]`.

#### Mode B — File, Module, or Architecture Audit
Use when asked to review specific files, a directory, a service, or an entire codebase.
- Map the module before reading line-by-line: public entrypoints, exported contracts/APIs, data flow, state ownership, external I/O boundaries, configuration, and existing test coverage.
- Prioritize architectural, security, correctness, and high-leverage maintainability issues over isolated local polish.

### Step 2: Expand Context (Prevent Diff Tunnel Vision)

Never judge diff hunks in isolation:
- Read enclosing functions, classes, and surrounding control flow.
- Check immediate callers, callees, and shared contracts (types, interfaces, DB schemas, migrations, API specs, configs).
- Inspect corresponding unit/integration tests to verify expected invariants and identify missing coverage.
- Explicitly note **trust boundaries** (where untrusted input enters), **state mutations**, and **external I/O** (DB, network, filesystem, queues).

### Step 3: Risk Triage & Progressive Reference Loading

Decide **before** opening any file in `references/`. Match the code signals observed in Steps 1–2 against the table below, load **only** the matching reference files, and skip the rest. (Load all references only for a comprehensive full-module or security/architecture audit.)

| Reference | Load when | Skip when |
| :--- | :--- | :--- |
| [correctness-and-robustness.md](./references/correctness-and-robustness.md) | Core business logic, state mutations/transitions, data transformations, error paths, retries, async/concurrency, resource lifecycles, or API/schema evolution | Docs, comments, copy-only, or formatting-only edits |
| [security.md](./references/security.md) | Authn/authz, multi-tenant data access, external/user input, SQL/NoSQL/shell/HTML/template sinks, file handling/paths, outbound network requests, crypto, secrets, dependencies, or infrastructure/IAM configs | Pure internal logic with no trust boundary, secrets, or sensitive sinks |
| [simplicity-and-maintainability.md](./references/simplicity-and-maintainability.md) | New modules/abstractions, refactors, public API design, complex conditionals/control flow, multi-file changes, or full-module audits | Small, localized bug fixes or trivial config tweaks |
| [performance-and-scalability.md](./references/performance-and-scalability.md) | Loops over dynamic/unbounded data, DB queries/indexes/migrations, network/RPC I/O, caching, file/stream processing, memory-heavy logic, hot request paths, or client UI rendering | Cold paths, static config, or tiny bounded collections |
| [testing-and-observability.md](./references/testing-and-observability.md) | Behavior changes, bug fixes, new or modified test suites, logging/metrics/error instrumentation, or production rollout/migration/feature-flag changes | Pure non-behavioral cleanup with no test, logging, or rollout impact |
| [ecosystem-pitfalls.md](./references/ecosystem-pitfalls.md) | Stack-specific code with non-obvious platform, runtime, or framework semantics — read only the matching section(s): Backend/APIs/DBs (§1), Frontend/Web/Mobile UI (§2), Systems/Concurrency/Runtime (§3), Infra/Config/CI (§4) | Pure domain/algorithmic code with no DB, UI, framework, runtime-concurrency, or CI/infra interaction |

### Step 4: Analyze & Classify Findings

Assign every finding a single severity and pillar tag (`Correctness`, `Robustness`, `Security`, `Simplicity`, `Maintainability`, `Performance`, `Testing`, `Observability`, `Compatibility`):

| Severity | Meaning | Examples |
| :--- | :--- | :--- |
| **Blocker** | Must fix before merge / release. | Exploitable security vulnerability, data loss/corruption, crash/deadlock/race condition, broken core requirement, unsafe breaking migration or contract. |
| **Major** | Should fix; high risk or severe cost. | Realistic edge-case bug, swallowed or broken error handling, serious bottleneck (e.g., unbounded N+1 query), major structural flaw, missing tests on high-risk logic. |
| **Minor** | Recommended improvement; low-to-moderate risk. | Clarity or simplicity improvement, awkward API ergonomics, minor edge-case/test/observability gap. |
| **Nit** | Optional polish; never blocks merge. | Small naming tweak or local cleanup. Cap to a few high-value items; drop trivial style preferences. |
| **Question** | Needs author clarification or external verification. | Ambiguous intent, undocumented invariant, or potential defect that depends on context outside visible code. |

#### Verdict Rules
Derive the overall verdict strictly from your findings:
- **`Request Changes`**: Any `Blocker` finding, or one or more unresolved `Major` findings.
- **`Approve with Minor Comments`**: Zero `Blocker` and zero `Major` findings; only `Minor`, `Nit`, or non-blocking `Question` items.
- **`Approve`**: No actionable issues found (or only optional `Nit`s).
- **`Needs Discussion`**: Fundamental architectural direction is unclear or blocking `Question`s must be resolved before judging correctness.

### Step 5: Pre-Output Verification Gate

Before emitting the final review, verify every item:
1. **Location accuracy**: Every cited file path, symbol, and line range was directly inspected in this session.
2. **False-positive check**: For every claimed bug or vulnerability, verify that upstream middleware, callers, types, schemas, or DB constraints do not already enforce the check or handle the error.
3. **Actionability**: Every `Blocker` and `Major` finding clearly explains *concrete impact* and provides a *specific fix* (with a minimal snippet when clarifying).
4. **Noise audit**: Remove speculative "just in case" comments, formatter/linter trivia, and unnecessary abstraction suggestions.
5. **Verdict consistency**: Confirm the verdict strictly matches the severity table above.
6. **Read-only check**: Confirm no repository files were modified.

### Step 6: Render the Report

Load [review-report-template.md](./resources/review-report-template.md) and choose the matching format:
- **Variant A (PR / Diff Review)**: Standard template for multi-hunk or non-trivial changes.
- **Variant B (File / Module / Architecture Audit)**: Audit template with health summary, prioritized table, and remediation sequence.
- **Variant C (Compact Review)**: Lightweight format for trivial, low-risk diffs (< ~30 LOC).

Always include a **Verification Scope** note stating clearly what was inspected statically and what was *not* executed (e.g., tests, type-checkers, or runtime verification not run). Close with a brief offer to apply selected fixes or explore any finding further if the user wishes.
