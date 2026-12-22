---
name: grill
description: Structured interview engine to stress-test ideas, plans, architectures, or workflow specs in rounds—stateless in-chat, repo-backed (CONTEXT.md/ADRs), or workflow loops.
argument-hint: "Topic, plan, or design to stress-test"
---

# Grill

Stress-test ideas and decisions in focused rounds until hidden assumptions are gone.

## Method

1. **Map the decision tree**: Identify the current **frontier**—decisions whose prerequisites are settled. Never ask questions that depend on still-open questions from the same round.
2. **Work in rounds**: Ask the entire frontier in one message (`Q1`, `Q2`, ...). Give a recommended answer with a one-line rationale for each so the user can accept or redirect quickly, then wait for their reply.
3. **Facts vs decisions**: Look up codebase, config, and filesystem facts yourself using tools—don't ask the user what you can inspect. Put trade-offs and choices to the user.

## Modes

Infer the mode (or ask if ambiguous):

- **Stateless (in-chat)**: For brainstorming, prose, strategy, or outside a repo. Create zero disk files. Finish with a concise **Sharpened Brief** (Core Vision, Settled Decisions, Accepted Trade-offs, Next Steps) and confirm it with the user.
- **Repo-backed (architecture & features)**: Orient against `CONTEXT.md`/`CONTEXT-MAP.md` and `docs/adr/` first. As decisions settle inline, update/create `CONTEXT.md` for canonical terms and draft `docs/adr/NNNN-<slug>.md` for hard-to-reverse choices; flag contradictions with existing docs. Finish by summarizing settled decisions, linking docs, and pointing to `/spec` or `/implement`.
- **Workflow loops**: For recurring personal/team workflows. Identify each loop's **Trigger** (event or schedule), **Checkpoint** (human gate pushed as far right as feasible), and **Brief** (decision-ready summary, not raw drafts). Write self-contained specs to `docs/workflows/<name>.md` and context notes to `NOTES.md`.

## Reset on Confusion

If the user says "wait, what?" or seems lost: stop immediately, drop jargon, re-anchor in `CONTEXT.md` terms if available, and restate plainly: what we're doing, the single core decision, a concrete example/before-after, and why it matters. Ask whether that framing lands before continuing.

Done when the frontier is empty, no decisions are silently assumed, and mode deliverables are complete.
