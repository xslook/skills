# Performance & Scalability Reference

**Load when**: Reviewing loops over dynamic/unbounded data, database queries/indexes/migrations, network/RPC calls, caching, file/stream processing, memory-heavy logic, hot request paths, or client UI rendering.

Focus on **order-of-magnitude bottlenecks, unbounded growth, I/O amplification, and contention**—never waste review noise on premature micro-optimizations on cold paths.

---

## 1. Algorithmic Complexity & Hot-Path Cost

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| Nested loops doing linear scans (`.find`, `.includes`, linear search) over growing collections inside another loop | Hidden $O(n^2)$ CPU spikes as tenant/dataset size grows | Pre-index into a hash map or set for $O(n)$ lookup when collection sizes are unbounded. |
| Repeatedly compiling regexes, parsing configs/templates, or building heavy clients inside per-request or tight loops | Unnecessary CPU and GC churn on hot paths | Hoist constant compilation/initialization to module/startup scope and reuse pooled clients. |
| Repeated string concatenation or full slice/array reallocation/cloning inside loops | Quadratic memory copying and GC pauses | Use builders/buffers or pre-size collections when length is known. |
| Sorting entire large datasets when only top-$K$, min/max, or existence is needed | Wasted $O(n \log n)$ work and memory | Use linear scan, heap/top-$K$, or push `ORDER BY ... LIMIT K` to the database. |

---

## 2. Database & Storage Access

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| **N+1 Queries**: Issuing a DB query inside a loop over query results (including hidden ORM lazy-loading during serialization) | Latency and DB load scale linearly with row count; pool exhaustion under traffic | Batch with `WHERE id IN (...)`, SQL joins, or explicit eager loading / DataLoader. |
| Unbounded queries (`SELECT *` without `LIMIT`/pagination) on tables that grow over time | Memory exhaustion, slow queries, and response timeouts in production | Enforce pagination (prefer cursor/keyset pagination over deep `OFFSET` for large tables) and select only needed columns when rows are wide. |
| New `WHERE`, `JOIN`, or `ORDER BY` filters on large tables lacking matching or selective indexes (or wrapping indexed columns in functions like `LOWER(email)`) | Full table scans degrade latency nonlinearly as data grows | Verify index coverage (including leading column order for composite indexes) or functional/expression indexes. |
| Long-running transactions or DDL migrations locking hot tables (e.g., non-concurrent index creation, full-table rewrites) | Write stalls, lock-wait timeouts, and cascading outages during deploy | Keep transactions minimal (zero external HTTP calls inside DB transactions); use online/concurrent index creation and batched backfills. |
| High-frequency updates/deletes on hot rows or unbatched row-by-row inserts in bulk jobs | Lock contention, WAL/replication lag, and I/O saturation | Batch bulk writes (`INSERT ... VALUES ...` / copy / chunked updates) and avoid single-row counter hotspots where possible. |

---

## 3. Network, I/O & Caching

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| Sequential `await`/RPC calls inside loops for independent requests | Total latency becomes sum of all round trips instead of max | Batch via bulk endpoint or parallelize with bounded concurrency (never unbounded `Promise.all` over thousands of items). |
| Unbounded in-memory caches (plain `Map`/`dict` growing forever without max size or TTL) | Guaranteed memory leak / OOM crash over hours or days | Require bounded capacity (LRU/LFU) and/or TTL eviction, plus clear invalidation semantics. |
| Cache stampede / thundering herd on hot expired keys, or caching negative/error responses unintentionally | Simultaneous cache misses hammer DB during expiry; transient error cached as permanent failure | Use request coalescing (`singleflight`), jittered TTLs, or stale-while-revalidate on hot keys; never cache transient errors. |
| Cache invalidation missing on secondary write paths (bulk updates, background jobs, deletes) | Users observe stale or inconsistent data indefinitely | Trace every write path affecting cached entities, or prefer shorter TTLs / versioned keys. |
| Re-creating HTTP/DB/gRPC clients per request instead of reusing connection pools | Exhausted ephemeral ports, TLS handshake overhead, and connection churn | Share long-lived pooled clients with sensible pool limits and idle timeouts. |

---

## 4. Memory, Streaming & Contention

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| Reading entire uploaded files, exports, or large DB result sets into memory before processing/sending | OOM crashes under concurrent large requests | Stream chunk-by-chunk with bounded buffers and backpressure. |
| Blocking an async event loop or shared worker pool with synchronous file I/O, compression, crypto, or heavy CPU loops | Stalls unrelated requests sharing the same event loop/runtime | Use async I/O and offload heavy CPU tasks to worker threads/pools. |
| Coarse global locks guarding hot shared maps or slow operations | Thread starvation and poor multi-core scaling | Narrow critical sections, shard locks, or use lock-free/copy-on-write structures for read-heavy data. |

---

## 5. Frontend & Client Efficiency

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| Unstable inline object/callback references or broad context subscriptions triggering full-tree re-renders on every keystroke/scroll | Sluggish UI, dropped frames, battery drain on mobile | Narrow state subscriptions, keep transient UI state local, and memoize only where re-render cost is real. |
| Synchronous layout reads interleaved with DOM writes in loops (layout thrashing), or unvirtualized lists of 1,000+ DOM nodes | Janky scrolling and frozen main thread | Batch DOM reads/writes; virtualize/window large lists and paginate data. |
| Importing an entire heavy library (date/icon/utility bundles) for a single trivial helper in client bundles | Bloated JS bundle and slower initial load / Time to Interactive | Use tree-shakeable subpath imports or native platform APIs (`Intl`, `URL`, `structuredClone`). |

---

## False-Positive Guardrails (Do Not Flag)

- **Know the scale first**: An $O(n^2)$ loop over a fixed list of ≤ 10 config keys or menu items is completely fine—do **not** flag it if simplifying costs readability.
- **Avoid premature micro-optimizations**: Do not suggest complex caching, manual memoization, or bit-twiddling unless the path is demonstrably hot, I/O-bound, or scales with untrusted/unbounded input.
- **Always estimate real blast radius**: State whether the bottleneck grows with request rate, user count, table size, or payload size.
