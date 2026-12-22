---
name: go-spec
description: Engineering standards and references for designing, scaffolding, implementing, refactoring, debugging, testing, or reviewing Go code (.go, go.mod, go.work).
---

# Go Engineering Standards

Production-grade defaults for Go services, CLIs, workers, and libraries.

## Workflow

1. **Check `go.mod`** (`go` + `toolchain` directives) before writing code; never use APIs newer than the project baseline.
2. **Classify the task**:
   - **Brownfield**: inspect existing conventions first ([greenfield_and_brownfield.md §2](./references/greenfield_and_brownfield.md#2-brownfield-modification-sop)).
   - **Greenfield**: pick a layout below, then follow [greenfield_and_brownfield.md §1](./references/greenfield_and_brownfield.md#1-greenfield-scaffolding-sop).
3. **Load only the matching reference(s)** below, implement, run available verification gates, and report any gate you couldn't run (missing tool, offline).

## Core Standards

- **Brownfield precedence**: Match an existing repo's conventions (logger, error lib, layout, testing) over greenfield defaults below. Version baseline, explicit errors, context propagation, and bounded goroutines still apply to all new code.
- **Errors**: Handle every error explicitly. Wrap with `fmt.Errorf("...: %w", err)`, inspect with `errors.Is`/`errors.As` (`errors.AsType` on Go 1.26+), never match error text. Handle each error once—don't log and return.
- **Context & concurrency**: Pass `ctx context.Context` first for I/O or cancellable work; never store it in structs. Every background goroutine (including `ListenAndServe`) needs an owner tracking exit (`sync.WaitGroup`, `errgroup`) and a stop signal (`<-ctx.Done()`).
- **Interfaces**: Define small (1–2 method) interfaces on the consumer side; accept interfaces, return concrete structs.
- **Global `slog` (no logger passing)**: Configure once via `slog.SetDefault()` at startup and call package-level `slog.*Context(ctx, ...)` directly—don't pass `*slog.Logger` as arguments or struct fields in your own packages (third-party APIs requiring one are fine). Prefer `"key", val` pairs over `slog.Attr` constructors.
- **Modern Go & hygiene**: Use modern idioms compatible with `go.mod` ([modern_go.md](./references/modern_go.md)). Drain/close HTTP bodies and SQL rows/txs; configure explicit HTTP client timeouts.
- **Docs**: Write complete-sentence GoDoc on exported APIs starting with the identifier's name; add `ExampleXxx()` tests for non-trivial public APIs. Inline comments should explain *why* (invariants, locks, trade-offs), not syntax.

## Scale & Layout

| Scale | Criteria | Layout | Reference |
| :--- | :--- | :--- | :--- |
| Small | < 1k LoC, single focus | Root `main.go` + `internal/` | [§2](./references/scale_and_structures.md#2-small-project-specification-root-main--internal-layout) |
| Medium | 1k–15k LoC, standalone API | `cmd/<app>/`, `internal/`, `pkg/` | [§3](./references/scale_and_structures.md#3-medium-project-specification-standard-go-project-layout) |
| Large | > 15k LoC, multi-domain DDD | `internal/{domain,usecase,adapter}` | [§4](./references/scale_and_structures.md#4-large-project-specification-clean--hexagonal--ddd-architecture) |

Use `go.work` for multi-module workspaces.

## Reference & Template Router

Load only what the current task needs:

| Load when | Path |
| :--- | :--- |
| Choosing version-gated idioms (`wg.Go`, `synctest`, `errors.AsType`, `new(expr)`, `math/rand/v2`), or considering generics | [references/modern_go.md](./references/modern_go.md) |
| Designing/scaffolding directory layout or `go.work` | [references/scale_and_structures.md](./references/scale_and_structures.md) |
| Starting a new service (graceful shutdown) or modifying a brownfield repo (compat patterns) | [references/greenfield_and_brownfield.md](./references/greenfield_and_brownfield.md) |
| Configuring `slog`, request-ID handler, RED metrics, OTel (opt-in), or k8s health probes | [references/logging_and_observability.md](./references/logging_and_observability.md) |
| Writing table tests, fakes, `synctest` tests, `b.Loop()` benchmarks, or fuzz tests | [references/testing_and_quality.md](./references/testing_and_quality.md) |
| Designing error types/wrapping, `errgroup`, worker pools, or channel ownership | [references/errors_and_concurrency.md](./references/errors_and_concurrency.md) |
| Designing interfaces, naming, HTTP/SQL resource handling, `os.Root`, timers, or constructor DI | [references/idiomatic_go_best_practices.md](./references/idiomatic_go_best_practices.md) |
| Building a single-binary `html/template` web UI with CSP/CSRF (use `web-dashboard` for OKLCH admin dashboards) | [references/web_ui_and_templating.md](./references/web_ui_and_templating.md) |
| Writing GoDoc, `ExampleXxx`, `Deprecated:`, or `TODO` annotations | [references/documentation_and_comments.md](./references/documentation_and_comments.md) |
| Copying starter configs or skeletons | [golangci.yml](./templates/golangci.yml), [Makefile](./templates/Makefile), [standard_table_test.go](./templates/standard_table_test.go), `templates/web/` |

## Verification

Run the checks available in the repo (see [templates/Makefile](./templates/Makefile)):

```bash
go mod tidy && go mod verify
go fix ./...                              # Go 1.26+ modernizers, before fmt
golangci-lint run --fix                   # or: go fmt ./...
go vet ./... && golangci-lint run
go test -race -shuffle=on -coverprofile=coverage.out -covermode=atomic ./...
govulncheck ./...                         # or: go tool govulncheck ./...
```
