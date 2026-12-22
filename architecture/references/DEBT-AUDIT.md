# Architecture Review & Technical Debt Audit

A **`scan`** uses the deepening lens ([DEEPENING.md](DEEPENING.md)). A **`tech-debt`** audit covers all categories below.

## Debt Categories
| Type | Examples | Risk if unaddressed |
|---|---|---|
| **Code** | Duplicated logic, poor abstractions, Fowler smells | Bugs, developer drag |
| **Architecture** | Shallow modules, tangled coupling, seam leaks, wrong data store | Scalability ceilings, hard regressions |
| **Test** | Flaky/slow suites, internal coupling, missing integration seams | Regressions ship unnoticed |
| **Dependency** | Unmaintained libs, major drift, known CVEs | Security issues, build breakage |
| **Documentation** | Missing runbooks, stale READMEs, missing `CONTEXT.md`/ADRs | Onboarding friction, downtime |
| **Infrastructure** | Missing IaC, manual deploys, no observability | Slow recovery, silent failures |

## Prioritization Scoring
Score each candidate 1–5 with a one-line justification per score:
- **Impact (1–5)**: drag on team/product (`5` = blocks work daily).
- **Risk (1–5)**: probability × severity of failure (`5` = likely outage, data loss, or security incident).
- **Effort (1–5)**: implementation cost (`1` = < 1 day, `3` = ~1 sprint, `5` = multi-sprint).

$$\text{Priority} = (\text{Impact} + \text{Risk}) \times (6 - \text{Effort})$$

| Score | Tier | Action |
|---|---|---|
| ≥ 30 | **Now** | Schedule this sprint |
| 15–29 | **Next** | Next 1–2 cycles |
| < 15 | **Later** | Track; revisit if churn rises |

**Override:** `Risk = 5` always lands in **Now** (split into smaller items if needed).

## Audit Process
1. **Scope hotspots**: Rank by churn × complexity using `scripts/hotspots.sh` (read-only, requires `bash` and `git`):
   ```bash
   bash scripts/hotspots.sh --repo <target-repo>
   bash scripts/hotspots.sh --repo <target-repo> --file <hotspot> --since "3 months ago"
   ```
   If not a git repo, fall back to file sizes and user input. Ask where the team feels the most friction—that outranks metrics.
2. **Scan**: Check shallowness signals ([DEEPENING.md](DEEPENING.md)), co-change coupling across modules (seam leaks), refactor-fragile tests, and dependency drift/CVEs (`npm outdated`, `pip list --outdated`, `go list -m -u all`, etc.).
3. **Verify**: Inspect actual code; drop any candidate without concrete file path evidence.
4. **Score & trim**: Keep the **top 5–10** candidates.
5. **Report**:
   - Copy [../assets/report-template.html](../assets/report-template.html) to `${TMPDIR:-/tmp}/architecture-review-<YYYYMMDD-HHMM>.html` and populate per [HTML-REPORT.md](HTML-REPORT.md). Share the path (and offer to open it).
   - Provide a markdown summary table in chat (Name · Category · I/R/E · Score · Tier · Files) plus top recommendation.
   - Each candidate includes: files, problem, solution, I/R/E score, dependency category (for deepening candidates), and a **Before/After diagram**.
6. **Next steps**: Offer Design-It-Twice for the top candidate, an ADR draft, or a phased refactor plan—don't execute unasked.
