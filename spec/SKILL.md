---
name: spec
description: Turn agreed discussions into actionable specifications, tracer-bullet ticket graphs with blocking edges, or async discovery questionnaires.
argument-hint: "Spec topic, ticket breakdown, or questionnaire target"
---

# Spec & Planning

Synthesize agreed context into crisp specs, vertical-slice ticket graphs, or targeted questionnaires.

## 1. Specification

Synthesize what has already been agreed and verified in the repo—don't re-interview the user. Check `CONTEXT.md` for domain vocabulary, respect `docs/adr/`, and choose testing seams at the highest viable public interface.

Save to the issue tracker or `docs/specs/<feature-slug>.md`:

```markdown
# Spec: <Feature Title>
## Problem Statement
## Solution
## User Stories
## Implementation Decisions   # modules, public contracts, schema/migrations, ADR refs (no fragile line numbers)
## Testing Decisions          # public seams under test, coverage expectations, prior art
## Out of Scope
```

## 2. Tracer-Bullet Tickets

Split a spec into a **task graph** of vertical slices:
- Each ticket cuts a narrow, end-to-end verifiable path through all needed layers and fits in a single session.
- Isolate **prefactoring** as the first ticket. Use **expand-contract** for wide refactors (add new → migrate callers → remove old).
- Declare explicit **blocking edges** (`Blocked by: ...`) rather than arbitrary sequential ordering; unblocked tickets form the initial frontier.

Publish to the issue tracker (native blocking links + `ready-for-agent` label) or `.scratch/<feature-slug>/issues/<NN>-<slug>.md` with: **What to build**, **Blocked by**, **Status**, and **Acceptance Criteria** checkboxes. Confirm granularity and dependency edges with the user.

## 3. Discovery Questionnaire

Use when blocked on knowledge held by someone else (stakeholder, client, external team):
1. First clarify **who** it's going to (role, context level) and **what decisions/facts** are needed back.
2. Write priority-ordered questions targeting the gap; add *Why this matters* for sensitive or ambiguous items. Save to `docs/questionnaires/<slug>.md` with a one-paragraph briefing and response spaces.
