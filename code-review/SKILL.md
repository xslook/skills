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

Load **only** the reference guides relevant to what the code actually touches (load all of them for a comprehensive security/architecture audit):

| Code Signals / Change Characteristics | Reference to Load |
| :--- | :--- |
| Core logic, state transitions, error paths, retries, async/concurrency, resource lifecycles, API/schema evolution | [correctness-and-robustness.md](./references/correctness-and-robustness.md) |
| External/user input, authn/authz, multi-tenancy, SQL/shell/HTML sinks, crypto, secrets, network calls, deps, IAM/configs | [security.md](./references/security.md) |
| New abstractions/modules, refactors, public APIs, complex conditionals, multi-file changes, module audits | [simplicity-and-maintainability.md](./references/simplicity-and-maintainability.md) |
| Loops over dynamic data, DB queries/indexes/migrations, RPC/I/O, caching, streaming/memory, hot paths, UI rendering | [performance-and-scalability.md](./references/performance-and-scalability.md) |
| Behavior changes, bug fixes, new or altered tests, logging/metrics/errors, rollouts/feature flags | [testing-and-observability.md](./references/testing-and-observability.md) |
| Stack-specific code (Backend/APIs/DBs, Frontend/Web/Mobile UI, Systems/Concurrency, Infra/CI) | [ecosystem-pitfalls.md](./references/ecosystem-pitfalls.md) |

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
- **PR / Diff Review**: Standard template for multi-hunk or non-trivial changes.
- **File / Module / Architecture Audit**: Audit template with health summary, prioritized table, and remediation sequence.
- **Compact Review**: Lightweight format for trivial, low-risk diffs (< ~30 LOC).

Always include a **Verification Scope** note stating clearly what was inspected statically and what was *not* executed (e.g., tests, type-checkers, or runtime verification not run). Close with a brief offer to apply selected fixes or explore any finding further if the user wishes.
