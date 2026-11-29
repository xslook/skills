# Code Review Report Templates

Select the template that matches the review scope and risk level.

**Formatting rules**:
- Omit empty severity sections rather than printing empty headings.
- Always cite exact file paths and line ranges (or symbols when reviewing an unnumbered snippet).
- Tag pre-existing issues outside the diff as `[Pre-existing]`.
- Always include **Verification Scope** so the reader knows what was checked statically vs. executed.
- Keep the review **read-only** by default; close by offering to apply selected fixes if requested.

---

## Variant A: Standard PR / Diff Review

Use for substantive pull requests, branch diffs, or multi-file changes.

````markdown
# Code Review: <Short Title or Branch / PR Summary>

- **Verdict**: `Approve` | `Approve with Minor Comments` | `Request Changes` | `Needs Discussion`
- **Scope**: `<branch/commit range or changed files summary>`
- **Risk Level**: `Low` | `Medium` | `High`
- **Findings**: `<N> Blocker · <N> Major · <N> Minor · <N> Nit · <N> Question`

## Summary
- <1 sentence describing what the change accomplishes>
- <1–2 bullets highlighting the primary risk areas or overall code quality assessment>

## Findings

### Blocker
#### 1. <Concise Issue Title> — `path/to/file.ext:L42-L58` (`<Pillar>`)
- **Issue & Impact**: <Concrete failure mode, exploit path, or data/runtime consequence.>
- **Suggestion**: <Specific fix direction.>
```<lang>
// Minimal before/after or corrected snippet when clarifying
```

### Major
#### 2. <Concise Issue Title> — `path/to/file.ext:L110` (`<Pillar>`)
- **Issue & Impact**: <Concrete failure mode or maintenance/performance cost.>
- **Suggestion**: <Actionable recommendation.>

### Minor
- **`path/to/file.ext:L74`** (`<Pillar>`): <Clear issue + concise fix.>

### Nit
- **`path/to/file.ext:L19`** (`<Pillar>`): <Optional polish.>

## Open Questions
- **`path/to/file.ext:L88`**: <Clarification or external invariant that could not be verified from visible code.>

## Strengths
- <1–3 brief, concrete observations of well-executed design, testing, or simplicity.>

## Verification Scope
- **Reviewed**: <Diff hunks, enclosing files, callers/tests inspected>
- **Not Verified**: <e.g., Static inspection only; unit tests, linters, and runtime checks were not executed.>

---
*No files were modified. Let me know if you'd like me to apply any of these fixes or dig deeper into a specific finding.*
````

---

## Variant B: File / Module / Architecture Audit

Use when reviewing whole files, directories, services, or overall module health.

```markdown
# Code Audit: <Module / Directory / File Name>

- **Overall Health**: `Strong` | `Solid with Targeted Gaps` | `Needs Attention` | `High Risk`
- **Scope**: `<files/directories audited>`
- **Findings**: `<N> Blocker · <N> Major · <N> Minor · <N> Nit · <N> Question`

## Executive Summary
<2–4 sentences summarizing architecture, primary strengths, and top risks.>

## Prioritized Findings Overview

| # | Severity | Pillar | Location | Summary | Effort |
| :- | :--- | :--- | :--- | :--- | :--- |
| 1 | `Blocker` | `Security` | `path/file.ext:L40` | <One-line summary> | `Low` |
| 2 | `Major` | `Robustness` | `path/file.ext:L112` | <One-line summary> | `Medium` |

## Detailed Findings

### Blocker
#### 1. <Concise Issue Title> — `path/to/file.ext:L40-L55` (`<Pillar>`)
- **Issue & Impact**: <Concrete failure scenario or structural risk.>
- **Suggestion**: <Targeted fix or refactoring step.>

### Major
#### 2. <Concise Issue Title> — `path/to/file.ext:L112-L140` (`<Pillar>`)
- **Issue & Impact**: <Concrete impact.>
- **Suggestion**: <Actionable recommendation.>

### Minor & Nit
- **`path/to/file.ext:L203`** (`<Pillar>`): <Concise improvement.>

## Architectural Strengths
- <2–3 concrete positives worth preserving during refactoring.>

## Recommended Remediation Sequence
1. **Immediate (Before Release / High Risk)**: <Blockers and critical security/correctness fixes.>
2. **Near-Term (Quick Wins)**: <High-value Major fixes with low effort.>
3. **Structural Follow-Ups**: <Broader maintainability, test, or scalability improvements.>

## Open Questions
- <Unverified assumptions about external callers, runtime deployment, or scale.>

## Verification Scope
- **Reviewed**: <Files/modules/tests inspected>
- **Not Verified**: <e.g., Static audit only; runtime profiling, load testing, and test suite execution not performed.>

---
*No files were modified. Reply if you'd like me to implement any of the recommended changes or draft a focused refactor plan.*
```

---

## Variant C: Compact Review (Small / Low-Risk Changes)

Use for tiny, straightforward changes (< ~30 LOC with low blast radius) to keep feedback proportional and fast to read.

```markdown
**Verdict**: `Approve` | `Approve with Minor Comments` | `Request Changes`
**Summary**: <1 sentence summarizing the change and overall assessment.>

**Findings**:
- **[Major]** `path/to/file.ext:L15` (`<Pillar>`): <Concrete impact + specific fix.>
- **[Minor]** `path/to/file.ext:L22` (`<Pillar>`): <Concise suggestion.>
*(Or: No actionable issues found.)*

**Verification Scope**: Static inspection of `<files>` only; tests/linters not executed.
*No files were modified—let me know if you want me to apply any suggested changes.*
```
