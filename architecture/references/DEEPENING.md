# Deep Module Design & Deepening

Design code with **substantial behavior behind a small interface**, placed at a clean seam.

## Vocabulary
- **Module**: Anything with an interface and implementation (function, class, package, or subsystem).
- **Interface**: Everything a caller must know to use the module correctly (types, invariants, ordering, errors, performance).
- **Implementation**: Internal code hidden behind the interface.
- **Depth**: Leverage at the interface—deep when broad capability sits behind a small interface; shallow when the interface rivals the implementation.
- **Seam**: Public boundary where behavior can be observed or altered without editing internals.
- **Port / Adapter**: Interface declared at a seam (port) and concrete object satisfying it (adapter).
- **Leverage**: Capability gained per unit of interface learned.
- **Locality**: Bugs, verification, and changes concentrate in one place instead of across callers.
- **Leak**: Knowledge callers must hold that belongs behind a seam (ordering rules, internal types, retry or pricing logic).

## Core Principles
- **Deletion Test**: Imagine inlining the module into callers. If complexity vanishes, it was a pass-through; if it reappears across *N* callers, it earns its keep.
- **Interface is the Test Surface**: Callers and tests cross the same seam. Mocking internal collaborators or reaching past the interface signals a flawed shape.
- **Pull Complexity Down**: Absorb complexity inside the module so callers stay simple; sensible defaults beat required configuration.
- **Define Errors Out of Existence**: Prefer idempotent operations, total functions, and normalized inputs over sprawling exception lists.

## Shallowness Signals
- Interface surface (params, methods, flags, errors) comparable to implementation size.
- Pass-through methods forwarding the same signature.
- Temporal coupling (callers must invoke multiple methods in order for one outcome).
- Repeated conditionals or transforms across callers.
- Helpers extracted only for unit testing while bugs live in caller choreography.
- Understanding one concept requires opening many tiny files.

## When NOT to Deepen
- Rarely changed, stable code with no bugs (churn makes depth pay off).
- Crosses an ownership/deployment boundary the team won't change (record in an ADR instead).
- Merging would couple independent concepts that change for different reasons.
- Purely aesthetic, with no nameable locality or leverage gain.

## Module Design Workflow
1. List callers and what each must currently know (the *real* interface).
2. Classify dependencies below.
3. Sketch the target interface (entry points, invariants, errors, what moves behind the seam).
4. Run the Deletion Test on each module in the cluster.
5. Define the test strategy at the new interface and which old tests get deleted.
6. Present a Before/After diagram and wait for approval before refactoring.

## Dependency categories

When assessing a candidate for deepening, classify its dependencies. The category determines how the deepened module is tested across its seam.

### 1. In-process

Pure computation, in-memory state, no I/O. Always deepenable: merge the modules and test through the new interface directly. No adapter needed.

### 2. Local-substitutable

Dependencies that have local test stand-ins (PGLite for Postgres, in-memory filesystem). Deepenable if the stand-in exists. The deepened module is tested with the stand-in running in the test suite. The seam is internal; no port at the module's external interface.

### 3. Remote but owned (Ports & Adapters)

Your own services across a network boundary (microservices, internal APIs). Define a **port** (interface) at the seam. The deep module owns the logic; the transport is injected as an **adapter**. Tests use an in-memory adapter. Production uses an HTTP/gRPC/queue adapter.

Recommendation shape: *"Define a port at the seam, implement an HTTP adapter for production and an in-memory adapter for testing, so the logic sits in one deep module even though it's deployed across a network."*

### 4. True external (Mock)

Third-party services (Stripe, Twilio, etc.) you don't control. The deepened module takes the external dependency as an injected port; tests provide a mock adapter.

Mock **only at this port**, never the module's own internals. Keep the port narrow and phrased in your domain terms (`chargeCustomer(amount)`, not a mirror of the vendor SDK), so the mock stays trivial and vendor quirks stay inside the production adapter. Back the production adapter with a small set of contract tests against the vendor sandbox, where one exists.

## Choosing the category

Classify by the *hardest* dependency in the cluster. If you're unsure between two categories, pick the one with fewer seams. You can always add a port later, once a second adapter is actually needed.

| Category | Port at external interface? | Test with |
|---|---|---|
| In-process | No | Real code |
| Local-substitutable | No | Local stand-in |
| Remote but owned | Yes | In-memory adapter |
| True external | Yes | Mock adapter + contract tests |

## Seam discipline

- **One adapter means a hypothetical seam. Two adapters means a real one.** Don't introduce a port unless at least two adapters are justified (typically production + test). A single-adapter seam is just indirection.
- **Internal seams vs external seams.** A deep module can have internal seams (private to its implementation, used by its own tests) as well as the external seam at its interface. Don't expose internal seams through the interface just because tests use them.

## Testing strategy: replace, don't layer

- Old unit tests on shallow modules become waste once tests at the deepened module's interface exist; delete them.
- Write new tests at the deepened module's interface. The **interface is the test surface**.
- Tests assert on observable outcomes through the interface, not internal state.
- Tests should survive internal refactors, since they describe behaviour, not implementation. If a test has to change when the implementation changes, it's testing past the interface.

## Migration sequence

Deepen incrementally so that every step leaves the build green:

1. **Pin behaviour**: Write tests at the *new* interface first, initially delegating to the existing shallow modules. If the new interface can't express a behaviour the old tests cover, the interface is missing something, so fix it now.
2. **Move callers**: Migrate callers to the new interface one at a time. Each migration should be a small, reviewable diff.
3. **Absorb**: Move the shallow modules' logic behind the seam (make it private, inline it, or merge files).
4. **Delete**: Remove the old shallow modules and their tests once nothing references them, after confirming the new interface tests cover what they asserted.
5. **Record**: If the new seam placement would surprise a future reader, draft an ADR (see [ADR-FORMAT.md](ADR-FORMAT.md)).

Propose this sequence to the user with concrete file paths for each step. Don't execute it without their approval.
