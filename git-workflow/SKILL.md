---
name: git-workflow
description: Safe, non-interactive git operations for agents—committing, branching, syncing/rebasing, worktrees, conflict resolution, undo/recovery, handoffs, releases, and destructive-command guardrails.
argument-hint: "'commit', 'sync', 'worktree', 'resolve-conflicts', 'undo', 'handoff', 'release', or 'guardrails'"
---

# Git Workflow

Safe, non-interactive git conventions and procedures for agents.

## Core Rules

1. **Inspect first**: Run `git status --short --branch` and `git log --oneline -n 10` to check state and repo conventions (repo rules like `CONTRIBUTING.md` or commitlint win over defaults below).
2. **Never run interactive commands or pagers**: Agents have no TTY. Use `-m`/`-F -` for commits, `GIT_EDITOR=true` for `--continue`, `GIT_SEQUENCE_EDITOR=:` for non-interactive rebase, `--no-pager` (or `-n <N>`), and explicit paths instead of `git add -p`.
3. **Confirm before remote or destructive ops**: Get explicit user confirmation before `git push`, force-pushes (`--force-with-lease`, never `--force`), tag pushes, or history rewrites. Never rewrite shared branches (`main`, `master`, `release/*`)—use `git revert`.
4. **Stage explicitly**: Run `git add <paths>` (not `-A`/`.`) and inspect `git diff --cached --stat` before committing. Keep secrets (`.env`, keys, tokens) and unrelated files out.
5. **Back up risky history ops**: Create `backup/<branch>-$(date +%Y%m%d-%H%M%S)` before rewriting history, and report backup branches rather than silently deleting them.

## Core Operations

- **Commits**: Atomic Conventional Commits (`<type>(<scope>)!: <imperative summary>`, ≤ 72 chars, no trailing period). Body explains *why*. Verify with `git log -1 --format='%s%n%n%b'` and `git status`.
- **Branch sync**: Fetch default branch (`git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null || echo origin/main`), then `git rebase --autostash "$DEFAULT"` (or `git merge "$DEFAULT"` for shared branches). Push after rebase only with user confirmation and `--force-with-lease`. Branch names: `<type>/<short-kebab-desc>`.
- **Worktrees (`.worktrees/`)**: Add `.worktrees/` to `.git/info/exclude` (not tracked `.gitignore`). Create via `git worktree add .worktrees/<name> -b <branch> [base]`. Fresh worktrees lack `node_modules`, `.venv`, build output, and untracked `.env`. Before cleanup, confirm `git -C .worktrees/<name> status --short` is empty, then `git worktree remove` + `git worktree prune` (never `--force` unasked).
- **Conflicts**: During a **rebase**, `--ours` is upstream and `--theirs` is your commit (reverse of merge). Regenerate lockfiles rather than hand-editing. Verify zero markers with `git diff --check` and run tests.

## References & Scripts

| Task | Path |
| :--- | :--- |
| Conflict resolution (`zdiff3`, op detection, non-interactive continue) | [conflict-resolution.md](./references/conflict-resolution.md) |
| Polish history (`--fixup` + `--autosquash`, soft reset) | [history-and-recovery.md#a](./references/history-and-recovery.md#a-polish-history-before-a-pr-non-interactive) |
| Undo decision table (`revert`, `reset`, destructive checks) | [history-and-recovery.md#b](./references/history-and-recovery.md#b-undo-decision-table) |
| Recover lost commits/stashes (`reflog`, `fsck`) | [history-and-recovery.md#c](./references/history-and-recovery.md#c-recovering-lost-work) |
| Session/agent handoff template & secret check | [handoff.md](./references/handoff.md) |
| Tagging a release, SemVer changelog, deploy/rollback checklist | [release-and-deploy.md](./references/release-and-deploy.md) |
| Installing destructive-command guardrails | [guardrails.md](./references/guardrails.md) |
| Guard scripts & tests | [block-dangerous-git.sh](./scripts/block-dangerous-git.sh), [pre-push-protect.sh](./scripts/pre-push-protect.sh), [test-guardrails.sh](./scripts/test-guardrails.sh) |
