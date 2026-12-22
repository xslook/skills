---
name: implement
description: Implement features, bugfixes, or specs via single-session TDD vertical slices or concurrent multi-ticket subagents in git worktrees.
argument-hint: "Spec path, ticket ref, or work description"
---

# Implement

Deliver changes in small, testable vertical slices verified through public seams.

## Testing Approach

Test observable behavior through public seams—see [tests.md](tests.md) and [mocking.md](mocking.md) when designing tests or fakes. Avoid mocking internal collaborators, tautological assertions, or horizontal batching (writing all tests before all code).

## Mode A: Single-Session (Vertical-Slice TDD)

1. **Read & anchor**: Inspect the spec/ticket and `CONTEXT.md` domain terms. Clarify the public seam under test if non-obvious.
2. **Prefactor first** (when needed): Restructure without behavior change while keeping existing tests green.
3. **Slice loop**: For each requirement, write a failing test at the public seam → implement minimal code to pass → run the targeted test/typecheck → repeat.
4. **Verify & commit**: Run the full relevant test, typecheck, and lint suite. Self-review the diff using [`code-review`](../code-review/SKILL.md), then make an atomic commit referencing the ticket/spec.

## Mode B: Task Graph (Concurrent Worktrees)

For multi-ticket specs with blocking edges:
1. Identify the initial **frontier** (unblocked tickets). Ensure `.worktrees/` is listed in `.git/info/exclude` (not tracked `.gitignore`) and create integration branch `feat/<feature-name>`.
2. Optionally run a read-only exploration subagent to write notes to `.scratch/notes/`.
3. For each frontier ticket, create `git worktree add .worktrees/<ticket-id> -b ticket/<ticket-id> feat/<feature-name>` and dispatch an implementer subagent working in that worktree using Mode A internally.
4. As tickets pass local checks, merge into `feat/<feature-name>` with `--no-ff` (resolve conflicts via [`git-workflow`](../git-workflow/SKILL.md)), remove the worktree (`git worktree remove` + `git branch -d` + `git worktree prune`), and dispatch newly unblocked tickets.
5. After all tickets land, run the full test/lint/typecheck suite, run [`code-review`](../code-review/SKILL.md), and confirm `git worktree list` shows no leftover worktrees.
