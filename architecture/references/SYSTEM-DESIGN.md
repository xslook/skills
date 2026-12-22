# System Design & Scaling

Work top-down when designing services, subsystems, or platforms. State assumptions explicitly when numbers aren't provided. Use *service*/*component* for deployable units and *module*/*interface*/*seam* for code shape.

## 1. Requirements & Constraints
- **Functional**: core capabilities, workflows, and user journeys.
- **NFRs**: latency (p95/p99), throughput/QPS (avg and peak), availability (SLOs/SLAs), consistency (strong vs eventual per data type), durability, retention, privacy/compliance.
- **Constraints**: existing stack, budget, team size/skills, timeline.
- **Out of scope**: what is deliberately not designed.

## 2. Back-of-Envelope Estimation
Derive only the numbers that change design decisions: peak QPS (≈ 2–10× avg), read:write ratio, annual storage growth, payload sizes, fan-out. Show arithmetic; order-of-magnitude accuracy is enough to decide e.g. single Postgres vs sharding.

## 3. High-Level Architecture & Data Flow
- Component boundaries and responsibilities (each a deep module at its own scale).
- Contracts between components (endpoints, events, messages).
- Sync vs async edges (REST, gRPC, queues) and *why* for each.
- Storage choices (relational, document, KV, time-series, object) and dataset ownership.
- Mermaid diagram of components and primary request/data flows.

## 4. Scale, Resilience & Observability
- Scaling bottlenecks, statelessness, session handling, partitioning/sharding keys.
- Caching (cache-aside, write-through, TTL vs explicit invalidation) and consistency cost.
- Fault tolerance: timeouts everywhere, retries with backoff + jitter (idempotent ops only), idempotency keys, circuit breakers, DLQs, rate limiting, backpressure.
- SPOFs and failure modes ("if X is down, users see Y").
- Observability: key metrics, logs, and traces verifying SLOs.

## 5. Trade-offs & Evolution
- Make trade-offs explicit (complexity, cost, scalability, familiarity). Prefer the simplest design meeting NFRs with a clear next scaling step.
- List top risks and open questions.
- Draft an ADR for each hard-to-reverse choice (see [ADR-FORMAT.md](ADR-FORMAT.md)).

## Output Template
```md
# {System} Design
## Requirements (functional / NFRs / constraints / out of scope)
## Estimates (with arithmetic)
## Architecture (Mermaid diagram + component responsibilities)
## Data model & storage
## Key flows (sequence diagrams for 1–3 critical paths)
## Scale & resilience
## Trade-offs, risks, open questions
## Proposed ADRs
```
