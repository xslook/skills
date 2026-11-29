# Testing & Observability Reference

**Load when**: Reviewing behavior changes, bug fixes, new or modified test suites, logging/metrics/error instrumentation, or production rollout/migration changes.

Good tests **prove behavior under both expected and failure conditions** without coupling to internals; good observability ensures **on-call engineers can diagnose failures in minutes without exposing secrets**.

---

## 1. Test Coverage & Signal Quality

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| Bug fix submitted without a regression test reproducing the original failure | Same bug easily returns during a future refactor | Require a focused test that would fail before the fix and passes after. |
| Tests only cover the happy path while skipping boundaries, invalid inputs, error/retry paths, or authz denials | Critical failure modes (IDOR, null inputs, partial failures) go untested | Verify tests cover key invariants: empty/boundary values, expected error handling, and permission denials on sensitive routes. |
| Over-mocked / tautological tests that mock the unit under test or assert exact internal call sequences instead of outcomes | Tests pass while real behavior is broken, and break on every harmless refactor | Assert observable outputs, state transitions, and boundary contracts; limit mocks to true external I/O boundaries. |
| Weak assertions (`expect(res).toBeDefined()`, checking only HTTP `200` without verifying payload or persisted state) | Silent regressions pass CI green | Assert concrete state changes, response contracts, and error codes/messages. |
| Deleting, skipping (`.skip`/`xfail`), or loosening existing assertions without clear justification | Quietly disables regression protection | Ask for explicit rationale; confirm the change reflects an intentional contract change rather than hiding a breakage. |

---

## 2. Test Determinism & Reliability

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| Fixed `sleep()` waits, reliance on real wall-clock time (`new Date()`, `time.Now()`), or unseeded randomness | Flaky CI failures around midnight, DST, slow runners, or race windows | Inject fake/controllable clocks, wait on deterministic conditions/signals, and seed RNG deterministically. |
| Shared mutable global state, reused DB rows/temp files, or hardcoded ports across tests | Order-dependent tests and failures under parallel execution | Isolate test state per case (transactions, unique fixtures, ephemeral ports/dirs) and clean up reliably. |
| Unit tests hitting live external networks, third-party APIs, or machine-specific paths | Slow, brittle CI coupled to external uptime | Stub or record external HTTP/service boundaries in unit tests; keep live integration checks clearly segregated. |

---

## 3. Observability, Logging & Diagnostics

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| Logging sensitive data (passwords, tokens, `Authorization` headers, cookies, SSNs, raw payment/PII payloads) | Compliance breach and credential exposure in log storage | Redact or omit sensitive fields; log opaque IDs (`userId`, `requestId`) instead. |
| Unstructured string logs missing correlation/entity context, or cryptic errors like `"failed"` / `"invalid input"` | Slow incident triage when correlating distributed failures | Include structured key-value fields (`request_id`, `tenant_id`, `operation`, error reason) consistent with repo logging conventions. |
| Wrong log severity: `INFO`/`WARN` logging inside tight loops/hot paths, or `ERROR` for normal expected client `4xx` input errors | Log storage spikes, noisy alerts, and alert fatigue | Use `DEBUG` for high-volume diagnostic traces; reserve `ERROR` for actionable system/unexpected failures. |
| Critical background jobs, queues, or external integrations lacking failure/latency metrics or dead-letter visibility | Silent processing stalls go unnoticed until customers report them | Verify error counters, latency histograms, or failure alerts exist on critical asynchronous or revenue/auth paths. |
| Exposing internal stack traces, SQL errors, or hostnames in user-facing API responses | Leaks internal architecture and confuses end users | Log full diagnostic details server-side with a correlation ID; return clean, safe error messages externally. |

---

## 4. Rollout & Operational Readiness

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| High-blast-radius behavioral change (new billing flow, auth rewrite, query engine switch) shipped with no feature flag, dry-run, or safe rollback path | Requires emergency revert deploy under incident pressure | Consider gating risky rollouts behind config/feature flags and verifying backward-compatible rollback. |
| New required environment variable or config key without startup validation, documentation, or safe default | Runtime crash hours later when the code path is first hit in prod | Validate required config eagerly at boot and fail fast with a clear message naming the missing key. |

---

## False-Positive Guardrails (Do Not Flag)

- **Do not demand 100% line coverage**: Trivial getters, boilerplate DTOs, and pure wiring rarely justify dedicated unit tests if covered indirectly by integration tests.
- **Do not demand extra logging everywhere**: Over-logging creates noise and cost. Only flag missing observability on critical state transitions, silent failure branches, or hard-to-debug async/external boundaries.
- **Check existing integration/E2E suites** before claiming a behavior is completely untested.
