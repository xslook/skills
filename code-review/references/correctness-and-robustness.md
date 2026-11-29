# Correctness & Robustness Reference

**Load when**: Reviewing core business logic, state mutations, error paths, retries, async/concurrency, resource lifecycles, data transformations, or API/schema evolution.

Focus on **how the code fails under realistic edge cases, partial failures, concurrency, and evolving production data**—not just the happy path.

---

## 1. Functional Logic, Boundaries & Data Invariants

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| `<` vs `<=`, slice/pagination math, 0-based vs 1-based indexing | Off-by-one skips, duplicate page items, or out-of-bounds crashes | Check empty (`0`), single-element (`1`), exact page boundary, and max-value inputs. |
| Implicit assumptions that inputs/fields are non-null, non-empty, or truthy | `0`, `false`, `""`, `NaN`, or empty arrays/maps treated as missing or causing null-deref crashes | Distinguish *absent* from *falsy zero values*; verify nullability at entrypoints and destructuring sites. |
| Binary floating-point (`float`/`double`) used for currency, billing, or exact quantities | Rounding drift and reconciliation mismatches | Require integer minor units (e.g., cents) or fixed-precision decimal types. |
| Wall-clock time (`Date.now()`, `time.Now()`) used for elapsed durations, leases, or rate limits | NTP jumps or DST changes break expirations and produce negative durations | Use monotonic clocks for durations/timeouts; normalize persisted timestamps to UTC with explicit timezone handling. |
| String length/slicing on bytes vs characters, or case folding assumptions | Corrupted UTF-8, truncated multi-byte emoji/CJK text, broken locale comparisons | Verify byte vs rune/code-point/grapheme semantics where limits or UI truncation apply. |
| Ordering assumptions on hash maps, sets, or concurrent fan-out results | Non-deterministic output, flaky diffs, inconsistent hashing/signatures | Sort explicitly when order matters for contracts, pagination cursors, or serialization. |

---

## 2. State Transitions, Idempotency & Partial Failure

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| Mutating multiple stores or emitting side effects (emails, webhooks, charges) mid-transaction | Duplicate charges, phantom notifications, or split-brain state if DB commits fail or retry | Persist state first, use transactional outbox / idempotency keys, or design compensating rollback paths. |
| Non-idempotent handlers for retries, queue consumers, or webhook receivers | Duplicate records, double-billing, or corrupted counters on network retry / at-least-once delivery | Require idempotency keys, unique constraints, or conditional state transitions (`WHERE status = 'pending'`). |
| Unvalidated state machine jumps (setting `status = X` unconditionally) | Illegal transitions (e.g., `refunded -> shipped`, `cancelled -> active`) corrupt domain invariants | Enforce allowed prior states atomically in code and/or storage conditional updates. |
| Partial mutation of an in-memory object before a fallible step | Failed call leaves object or cache half-updated | Validate and compute new state before mutating, or roll back cleanly on failure. |

---

## 3. Error Handling & Fault Tolerance

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| Swallowed errors (empty `catch`, ignored return error, `_ = fn()`) | Silent data loss, stuck workflows, impossible production debugging | Handle explicitly, propagate with context, or document why ignoring is provably safe (e.g., best-effort cleanup). |
| Broad catch-all masking programming bugs (`catch (Exception)` returning default `null`/`[]`) | Hides typos, schema mismatches, or auth failures as "empty results" | Catch specific recoverable error classes; let unexpected invariant failures surface clearly. |
| Stripped error causes or generic re-throws without context | Root cause and stack trace lost in logs/alerts | Preserve original error/cause chain and add operation + entity identifiers (never secrets). |
| Outbound network, DB, or lock calls without explicit timeouts/deadlines | Slow downstream hangs exhaust threads/connections and cascade into full outage | Verify connect + read/request timeouts or propagated context deadlines on every external call. |
| Unbounded retries, zero backoff, missing jitter, or retrying non-retryable errors (`4xx`) | Retry storms amplify outages and double-execute failed mutations | Cap attempts, use exponential backoff + jitter, retry only transient errors on idempotent operations. |
| Unchecked external/third-party dependency failure bringing down non-critical flows | Secondary feature (analytics, recommendations) crashes primary checkout/login path | Isolate non-critical calls with timeouts and graceful fallbacks. |

---

## 4. Concurrency, Atomicity & Ordering

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| Check-then-act across separate queries or unlocked reads (TOCTOU) | Double-spend, duplicate unique entities, quota bypass under concurrent requests | Use atomic conditional writes, DB unique constraints, optimistic locking (`version`), or `SELECT ... FOR UPDATE`. |
| Shared mutable state (globals, module-level caches, structs) accessed across requests/threads | Data races, corrupted state, cross-request data leaks | Eliminate shared mutation, protect with proper synchronization, or isolate per request. |
| Multiple locks acquired in inconsistent order, or locks held across network/DB I/O | Deadlocks or severe tail-latency stalls | Establish strict lock ordering; copy needed state and release locks before I/O or callbacks. |
| Background tasks/goroutines/promises spawned without cancellation, error handling, or shutdown drain | Unhandled rejections, zombie work after client disconnect, data loss on deploy shutdown | Propagate cancellation signals, attach error handlers, bound concurrency, and drain cleanly on shutdown. |
| Read-modify-write inside weak DB isolation without conflict handling | Lost updates when two workers update the same row concurrently | Use atomic SQL updates (`SET count = count + 1`), optimistic concurrency tokens, or appropriate isolation level. |

---

## 5. Resource Lifecycle & Boundedness

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| Files, DB connections, rows/cursors, HTTP response bodies, or locks not released on error paths | Handle/connection pool exhaustion and process crashes under load | Use `defer`, `try/finally`, `with`, RAII, or `using` consistently—especially on early returns and errors. |
| Event listeners, timers, subscriptions, or observers registered without teardown | Memory leaks and duplicate handlers firing on repeated lifecycle mounts | Verify symmetric cleanup/unsubscribe on dispose, unmount, or shutdown. |
| Unbounded in-memory queues, channels, batch accumulators, or recursion depth | OOM crashes or stack overflows on traffic spikes or adversarial input | Enforce explicit upper bounds, backpressure, pagination, or iterative traversal. |

---

## 6. Backwards Compatibility & Safe Evolution

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| Renaming/removing DB columns, tightening `NOT NULL`, or changing wire formats in one deploy | Rolling deploys fail when old app instances read/write new schema (or vice versa) | Require expand-contract across deploys: add nullable/new field → dual-read/write & backfill → cut over → drop old. |
| Changing default behavior, enum wire values, error codes, or serialized formats of public APIs | Breaks existing clients, cached payloads, queued jobs, or persisted records | Maintain backward compatibility, version contracts, or verify all producers/consumers can migrate safely. |
| Persisted jobs/events deserializing renamed classes or changed payload shapes | In-flight queue messages crash workers during deploy | Ensure new code tolerates old payload shapes and old code tolerates additive fields. |

---

## False-Positive Guardrails (Do Not Flag)

- Do **not** demand defensive null/type checks on values already guaranteed by a sound static type system, validated boundary DTO, or enclosing invariant—unless crossing an untrusted serialization/FFI/reflection boundary.
- Do **not** flag intentional crash-on-startup ("fail fast") for invalid boot configuration as a robustness bug; failing early at startup is usually *more* robust than limping along misconfigured.
- Before flagging missing validation or transactions, check callers, middleware, and DB constraints to ensure the invariant isn't already enforced one layer up or down.
