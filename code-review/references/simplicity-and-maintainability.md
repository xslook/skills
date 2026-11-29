# Simplicity & Maintainability Reference

**Load when**: Reviewing new modules/abstractions, refactors, public API designs, complex conditionals, multi-file changes, or full-module audits.

Good code is **obvious to read, easy to change, and easy to delete**. Fight accidental complexity—including premature abstractions that look "clean" on paper while making control flow harder to trace.

---

## 1. Simplicity & Anti-Overengineering (YAGNI)

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| Premature abstractions: single-implementation interfaces, factory/strategy/registry hierarchies, or generic frameworks built for one concrete use case | Indirection slows navigation and debugging; wrong abstraction is harder to unwind than modest duplication | Prefer straightforward direct code until a second or third real use case (or genuine test seam) proves the shape of the abstraction. |
| Speculative config flags, unused extension hooks, or "future-proofing" branches with no current caller | Untested dead paths silently rot and double the reasoning surface | Delete unused generality; build only what current requirements demand. |
| Pass-through wrapper layers that merely forward parameters without translating boundaries or invariants | Boilerplate noise and fragmented call stacks | Collapse thin pass-through layers unless enforcing an architectural boundary (e.g., domain vs transport). |
| Clever one-liners, dense ternary chains, bitwise tricks, or metaprogramming where plain code works | High misread risk and subtle bugs during future edits | Favor boring, explicit control flow over clever brevity. |

---

## 2. Cognitive Load & Control Flow

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| Deep nesting (3+ levels of `if`/`for`/`try`) with happy path buried at the bottom | Readers must hold multiple active predicates in working memory | Invert conditions into early returns / guard clauses so the main path stays flat. |
| Long functions mixing orchestration, I/O, validation, and data transformation | Difficult to reason about, review, or unit-test independently | Separate pure business logic from I/O/transport wiring; keep each unit cohesive around one responsibility. |
| Boolean flag parameters (`process(data, true, false)`) or mode enums branching an entire function into unrelated behaviors | Call sites are unreadable; function becomes a tangled union of two workflows | Split into distinct, clearly named functions or pass an explicit options struct/object. |
| Hidden side effects inside functions named as queries/validators (`get*`, `is*`, `validate*` mutating DB/state) | Surprising bugs when callers invoke, reorder, or memoize them | Keep queries/validators side-effect free, or rename explicitly to reflect the mutation. |
| Temporal coupling (methods must be called in an undocumented secret sequence: `init()` → `prepare()` → `run()`) | Fragile call sites break subtly when reused | Enforce invariants via constructors, state types, or a single cohesive entrypoint. |

---

## 3. Cohesion, Coupling & Architectural Boundaries

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| Leaky abstractions exposing internal DB schemas, transport details, or vendor-specific errors through domain APIs | Callers couple to internals; swapping storage or updating schemas causes cascading rewrites | Translate external models and errors at module boundaries. |
| Duplicated source of truth (same business rule, validation, or derived value maintained in multiple places) | Copies drift silently and produce contradictory behavior | Centralize the single authoritative definition or derive secondary values cleanly. |
| Circular dependencies between modules or "God" utility/manager files accumulating unrelated concerns | Hard to test, refactor, or reason about ownership and initialization order | Invert dependencies cleanly or extract a small shared domain contract. |
| Shotgun surgery: adding one simple variant requires editing 6+ unrelated switch statements or files | High chance of missing a branch on future updates | Co-locate variant behavior or enforce exhaustive checks via the type system. |

---

## 4. Naming, Types & API Ergonomics

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| Misleading, overly generic (`data`, `info`, `manager`, `handle`, `process`), or stale names that contradict current behavior | Misleads readers into wrong assumptions about invariants or units | Use domain-precise names; include units in names/types when ambiguous (`timeoutMs`, `maxBytes`, `priceCents`). |
| Primitive obsession on safety-critical values (passing raw `string`/`int` for userId, tenantId, currency, or state tuples) | Easy to swap adjacent arguments (`transfer(to, from)`) or pass invalid states | Use named parameter objects, distinct domain types, or tagged unions to make illegal states unrepresentable. |
| Ambiguous return conventions (returning `-1`, `""`, or `null` to mean both "not found" and "error") | Callers forget to check sentinel values and propagate garbage downstream | Use explicit result/error/optional idioms standard to the language. |
| Reinventing utilities or patterns that already exist in the repository or standard library | Divergent edge-case behavior and extra maintenance surface | Reuse established codebase helpers unless there is a clear defect or mismatch. |

---

## 5. Change Hygiene & Codebase Fit

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| Mixing large mechanical refactors/renames with subtle behavioral changes in the same PR | Hides logic bugs in noisy diffs and complicates rollback | Suggest separating pure refactors from behavioral changes when diffs become hard to verify. |
| Dead code, unused parameters/imports, commented-out code blocks, or leftover debug prints | Confuses maintainers about what is actually active | Remove dead code—version control preserves history. |
| Comments narrating *what* obvious code does, or stale comments contradicting the code | Noise or active misinformation | Keep comments focused on *why* (non-obvious invariants, workarounds, external constraints); fix or remove stale comments. |

---

## False-Positive Guardrails (Do Not Flag)

- **Do not nitpick subjective style** (brace placement, helper extraction preference, functional vs imperative loops) when the code is already clear, idiomatic for the repo, and free of bugs.
- **Do not demand DRY at the expense of clarity**: A few lines of clear, local duplication across independent features is often *better* than a tangled shared helper with boolean flags.
- **Keep severity realistic**: Most simplicity and readability findings are `Minor` or `Nit`. Reserve `Major` for structural flaws that actively breed bugs, break module boundaries, or impose severe ongoing maintenance cost.
