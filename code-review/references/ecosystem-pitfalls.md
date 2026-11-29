# Ecosystem Pitfalls Reference

**Load when**: Reviewing stack-specific code where non-obvious platform, runtime, or framework semantics frequently cause subtle bugs. Read only the section(s) matching the code under review.

---

## 1. Backend, APIs & Databases

- **SQL `NULL` three-valued logic**: `col != 'x'` and `col NOT IN (subquery)` silently drop rows (or return empty sets if the subquery yields any `NULL`). Use `IS DISTINCT FROM`, explicit `IS NULL`, or `NOT EXISTS`.
- **External I/O inside DB transactions**: Calling external HTTP APIs or queues while holding an open DB transaction pins connection pool slots and locks rows for seconds, triggering pool exhaustion and deadlocks. Commit state first or use an outbox pattern.
- **ORM implicit behavior**: Watch for silent N+1 lazy loading during JSON serialization, detached-entity mutations unexpectedly flushed on session commit, and `findOne` returning arbitrary rows without deterministic `ORDER BY`.
- **HTTP semantics & idempotency**: `GET`/`HEAD` must never mutate state (prefetches/crawlers trigger them); `PUT`/`DELETE` should be idempotent; avoid returning `200 OK` with an error body when consumers rely on HTTP status codes.
- **JSON 64-bit integer precision**: JavaScript `Number` loses precision above `2^53 - 1` (`9007199254740991`). Serialize 64-bit IDs (Snowflake, `int64`/`BIGINT`) as strings in JSON APIs consumed by browsers.
- **Webhook & queue delivery reality**: Assume **at-least-once** and **out-of-order** delivery. Guard state updates with event timestamps/versions and deduplicate by provider event ID.
- **Timezone & calendar math**: Adding `24 * 3600` seconds is not "tomorrow at the same local time" across DST transitions; never strip timezone offsets when parsing ISO-8601 inputs.

---

## 2. Frontend, Web & Mobile UI

- **Async race conditions in UI state**: Rapid typing, filtering, or route switching causes slower earlier responses to overwrite newer state. Require request cancellation (`AbortController`), request-ID/sequence checks, or managed query caches.
- **Stale closures & unstable effect dependencies**: Event handlers, timers, or effects capturing outdated state/props silently operate on old data; recreating objects/functions inline inside effect dependency arrays causes infinite fetch/render loops.
- **Duplicated derived state**: Copying props or server data into local mutable state (`useEffect` syncing props to state) creates flicker and desync bugs. Derive values during render or use a single source of truth.
- **SSR / Hydration mismatches**: Reading `window`, `localStorage`, `Date.now()`, `Math.random()`, or locale-dependent formatting during initial server/client render causes hydration errors and visual flash.
- **Unsafe DOM / URL sinks**: Watch for `innerHTML`, `dangerouslySetInnerHTML`, `v-html`, unvalidated `<a href={userUrl}>` (allowing `javascript:` execution), and `target="_blank"` handling.
- **Lifecycle leaks (Web & Mobile)**: Uncancelled timers, `window`/`document` listeners, WebSockets, streams, animation controllers, or scroll/text controllers not disposed on unmount/dispose leak memory and throw post-dispose state errors.
- **Accessibility fundamentals**: Interactive `<div onClick>` instead of `<button>`/`<a>` breaks keyboard and screen-reader users; modals need focus management and Escape handling; icon-only buttons need accessible labels (`aria-label`).

---

## 3. Systems, Concurrency & Runtime Semantics

- **Task / goroutine / thread leaks**: Spawning background workers without passing a cancellation context/signal, or blocking forever sending to an unbuffered channel when the receiver exits early on error.
- **Locking hazards**: Copying a mutex/lock by value (e.g., passing a struct containing a mutex by value in Go), holding a non-async mutex across an `.await` point (deadlocking async executors in Rust/Python/JS), or re-entering a non-reentrant lock.
- **Slice, view & buffer aliasing**: Mutating a sub-slice, view, or pooled byte buffer that shares backing memory with another owner silently corrupts unrelated data. Copy before mutating or clarify ownership.
- **Integer overflow, truncation & signedness**: Casting `uint64 -> int64`, `size_t -> int`, or arithmetic on untrusted sizes/offsets (`len + headerSize`) can wrap around, bypassing bounds checks or allocating tiny buffers.
- **Partial reads/writes on streams & sockets**: A single `read()`/`write()` on sockets, pipes, or compressed streams may transfer fewer bytes than requested. Use full-read/write loops (`io.ReadFull`, `write_all`).
- **Non-atomic file writes**: Writing directly over a config or state file leaves a half-written corrupted file on crash or concurrent read. Write to a sibling temp file, flush/fsync, and atomically rename.
- **UTF-8 byte vs character indexing**: Slicing strings by byte index panics or splits multi-byte UTF-8 sequences (Rust panics on non-char boundaries; Go/C silently emits invalid UTF-8).

---

## 4. Infrastructure, Config & CI/CD

- **Env var type & empty-string coercion**: `Boolean("false")` is `true` in JS/Python; `os.Getenv("X")` returning `""` is indistinguishable from unset unless checked explicitly (`LookupEnv` / key presence). Parse booleans/ints explicitly with strict validation.
- **Secrets in build artifacts & CI logs**: Passing secrets via Docker `ARG` or `ENV` bakes them into image layers (`docker history`); printing full env or unmasked curl commands leaks tokens into CI logs. Use runtime secret mounts (`--mount=type=secret`) and masked variables.
- **CI workflow script injection**: Interpolating untrusted PR metadata (`github.event.pull_request.title`, branch name, commit message, issue body) directly inside `run:` shell scripts allows arbitrary command execution in CI. Pass via environment variables and quote properly.
- **Missing container/service timeouts & limits**: HTTP servers without read/header/idle timeouts are vulnerable to Slowloris; containers/jobs without memory/CPU limits or graceful `SIGTERM` handling cause noisy node evictions and dropped in-flight requests.
