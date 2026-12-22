# Modern Go Idioms & Legacy Anti-Patterns

LLMs default to pre-1.21 Go idioms. Always check the `go` directive in `go.mod` before using version-gated APIs below.

## 1. Outdated vs Modern Quick Reference

| Legacy Pattern | Modern Idiom | Go | Notes |
| :--- | :--- | :--- | :--- |
| `interface{}` | `any` | 1.18+ | Built-in alias. |
| `ioutil.ReadFile`, `ioutil.ReadAll` | `os.ReadFile`, `io.ReadAll` | 1.16+ | `io/ioutil` is deprecated. |
| `rand.Seed(time.Now().UnixNano())` | *(delete line)* | 1.20+ | `math/rand` auto-seeds; prefer `math/rand/v2` on 1.22+. |
| `sort.Slice(s, func(i, j int) bool ...)` | `slices.SortFunc(s, func(a, b T) int ...)` | 1.21+ | Type-safe, no index swapping. |
| Custom contains loop | `slices.Contains(s, target)` | 1.21+ | Stdlib `slices` helper. |
| Custom min/max helpers | `min(a, b)`, `max(a, b)` | 1.21+ | Built-ins for ordered types. |
| `sync.Once` + package var | `sync.OnceValue(fn)` / `sync.OnceValues(fn)` | 1.21+ | Lazy memoized initialization. |
| Manual cancel-detach goroutine | `context.WithoutCancel(ctx)` | 1.21+ | Keeps values (trace IDs), drops cancel/deadline. |
| Dedicated goroutine waiting on `<-ctx.Done()` | `stop := context.AfterFunc(ctx, fn)` | 1.21+ | Runs callback on cancellation without an idle goroutine. |
| `tt := tt` inside table tests | *(delete line)* | 1.22+ | Loop vars are per-iteration scoped. |
| `for i := 0; i < n; i++` | `for i := range n` (or `for range n`) | 1.22+ | Range over integer. |
| `math/rand` | `math/rand/v2` (`rand.N`, `rand.IntN`) | 1.22+ | Faster, cleaner generic API, auto-seeded. |
| Third-party router for simple HTTP | `mux.HandleFunc("GET /users/{id}", ...)` + `r.PathValue("id")` | 1.22+ | Method/wildcard routing; use `GET /{$}` for exact root match. |
| Hand-rolled slice chunking math | `for chunk := range slices.Chunk(s, n)` | 1.23+ | Iterator avoids index bugs. |
| Custom generator channels | `iter.Seq[V]`, `slices.Collect(seq)` | 1.23+ | Avoids goroutine leaks in generators. |
| `strings.Split` just to range | `strings.SplitSeq` / `FieldsSeq` / `Lines` | 1.24+ | Zero-slice-allocation iterators. |
| `context.Background()` in tests | `t.Context()` | 1.24+ | Canceled automatically when test ends. |
| `for i := 0; i < b.N; i++` | `for b.Loop()` | 1.24+ | Handles timer reset and prevents dead-code elimination. |
| `//go:build tools` in `tools.go` | `go get -tool <pkg>` & `go tool <pkg>` | 1.24+ | Pins tools natively in `go.mod`. |
| `filepath.Join(dir, untrusted)` | `root.Open(untrusted)` via `os.Root` | 1.24+ | Confines access; blocks `../` traversal. |
| `rand.Read` + hex for tokens | `rand.Text()` (`crypto/rand`) | 1.24+ | CSPRNG base32 string (≥ 128 bits). |
| `json:",omitempty"` on structs/`time.Time` | `json:",omitzero"` | 1.24+ | Omits zero-value structs and `time.Time`. |
| `wg.Add(1); go func(){ defer wg.Done() ... }` | `wg.Go(func() { ... })` | 1.25+ | Manages counter lifecycle automatically. |
| Hand-rolled CSRF double-submit cookies | `http.NewCrossOriginProtection()` | 1.25+ | Stdlib `Sec-Fetch-Site` / `Origin` enforcement. |
| `time.Sleep(...)` in concurrency tests | `synctest.Test(t, func(t *testing.T) { ... })` | 1.25+ | Synthetic time bubble; see [testing_and_quality.md](./testing_and_quality.md#4-concurrency--time-testing-synctest-go-125). |
| `var target *T; errors.As(err, &target)` | `target, ok := errors.AsType[*T](err)` | 1.26+ | Generic extraction; see [errors_and_concurrency.md](./errors_and_concurrency.md#12-error-matching-errorsis-errorsas-errorsastype). |
| Custom `ptr(v)` helper functions | `new(expr)` | 1.26+ | Built-in `new` accepts expressions to allocate initialized pointers. |
| Custom fan-out `slog.Handler` | `slog.NewMultiHandler(h1, h2)` | 1.26+ | Built-in multi-handler fan-out. |

*(For `wg.Go` examples, see [errors_and_concurrency.md](./errors_and_concurrency.md#22-syncwaitgroupgo-go-125); for `synctest`, see [testing_and_quality.md](./testing_and_quality.md#4-concurrency--time-testing-synctest-go-125).)*

## 2. Selected Modern Patterns

### 2.1 Lazy Initialization (`sync.OnceValue`, Go 1.21+)
```go
var getConfig = sync.OnceValue(func() *Config {
	return loadConfig()
})

func GetConfig() *Config { return getConfig() }
```

### 2.2 Detach Cancellation While Keeping Values (`context.WithoutCancel`, Go 1.21+)
For post-response work (e.g., audit logs) that must preserve trace/request IDs without failing when the client disconnects—still own the goroutine lifecycle:

```go
func logAuditAsync(ctx context.Context, wg *sync.WaitGroup, action string) {
	detached := context.WithoutCancel(ctx)
	wg.Go(func() {
		slog.InfoContext(detached, "audit record", "action", action)
	})
}
```

### 2.3 Safe Slice Chunking (`slices.Chunk`, Go 1.23+)
```go
func ProcessBatches(ctx context.Context, items []string, batchSize int) error {
	for batch := range slices.Chunk(items, batchSize) {
		if err := sendBatch(ctx, batch); err != nil {
			return fmt.Errorf("send batch: %w", err)
		}
	}
	return nil
}
```

## 3. Generics: When to Use vs Avoid

- **Good fits**:
  - Data structures (trees, caches, ring buffers, `SafeMap[K comparable, V any]`).
  - Type-agnostic collection helpers (`slices.Compact`, `maps.Keys`, `Filter[T any](s []T, keep func(T) bool) []T`).
  - Domain-agnostic wrappers (`Page[T any]{Items []T, Total int}`).
- **Avoid**:
  - Generic business services (`Service[T DomainEntity]`)—domain invariants and lifecycles differ per entity.
  - Replacing behavior interfaces (`[T io.Reader]`) when plain `io.Reader` works. Generics parameterize types; interfaces parameterize behavior.
  - `GenericHTTPHandler[Req, Resp]` glue that obscures concrete endpoints.
