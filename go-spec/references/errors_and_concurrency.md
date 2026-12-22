# Error Handling & Concurrency Safety

## 1. Error Handling

### 1.1 Wrapping (`%w`)
- Wrap errors across intermediate layers with `fmt.Errorf("<action> <id>: %w", ..., err)` — lowercase, no trailing punctuation, no `"failed to"` prefix, and don't repeat context the caller already adds.
- **Deliberate `%v` exception**: At a public API or system boundary where callers must *not* couple to internal driver/dependency errors, translate to your own sentinel/type or format with `%v` intentionally and document why.

```go
// Good: preserves chain for errors.Is / errors.As
if _, err := r.db.ExecContext(ctx, query, orderID); err != nil {
	return fmt.Errorf("update order status %s: %w", orderID, err)
}
```

### 1.2 Error Matching: `errors.Is`, `errors.As`, `errors.AsType`
- Never compare sentinels with `==` (breaks once wrapped) or inspect `err.Error()` strings.
- Name sentinels `ErrXxx` and error types `XxxError` (`errname` linter).

```go
var ErrNotFound = errors.New("resource not found")
if errors.Is(err, ErrNotFound) { /* 404 */ }

type ValidationError struct{ Field, Rule string }
func (e *ValidationError) Error() string {
	return fmt.Sprintf("field %s failed rule %s", e.Field, e.Rule)
}

// Go 1.26+
if valErr, ok := errors.AsType[*ValidationError](err); ok {
	slog.WarnContext(ctx, "invalid input", "field", valErr.Field)
}

// Go < 1.26
var valErr *ValidationError
if errors.As(err, &valErr) {
	slog.WarnContext(ctx, "invalid input", "field", valErr.Field)
}
```

### 1.3 Combining Errors & Writable `Close()`
Use `errors.Join` for independent failures (e.g., multi-field validation, closing writable files where a failed `Close()` can mean data loss):

```go
func writeReport(path string, data []byte) (err error) {
	f, err := os.Create(path)
	if err != nil {
		return fmt.Errorf("create report %s: %w", path, err)
	}
	defer func() {
		err = errors.Join(err, f.Close())
	}()

	if _, err := f.Write(data); err != nil {
		return fmt.Errorf("write report %s: %w", path, err)
	}
	return nil
}
```

### 1.4 Transport-Agnostic Domain Errors
Keep HTTP/gRPC status codes out of domain errors; map `Code → status` once at the transport boundary:

```go
package apperrors

import (
	"errors"
	"fmt"
)

// Code is a stable, machine-readable error category.
type Code string

const (
	CodeNotFound     Code = "NOT_FOUND"
	CodeInvalidArg   Code = "INVALID_ARGUMENT"
	CodeUnauthorized Code = "UNAUTHORIZED"
	CodeConflict     Code = "CONFLICT"
	CodeInternal     Code = "INTERNAL"
)

// Error carries a category, a safe client-facing message, and the wrapped cause.
type Error struct {
	Code    Code
	Message string // Safe for clients; never include internal details.
	Err     error  // Internal cause; logged, never returned to clients.
}

func (e *Error) Error() string {
	if e.Err != nil {
		return fmt.Sprintf("%s: %s: %v", e.Code, e.Message, e.Err)
	}
	return fmt.Sprintf("%s: %s", e.Code, e.Message)
}

func (e *Error) Unwrap() error { return e.Err }

func NotFound(msg string, cause error) *Error {
	return &Error{Code: CodeNotFound, Message: msg, Err: cause}
}

func InvalidArg(msg string, cause error) *Error {
	return &Error{Code: CodeInvalidArg, Message: msg, Err: cause}
}

// CodeOf extracts the category of err, defaulting to CodeInternal.
func CodeOf(err error) Code {
	if e, ok := errors.AsType[*Error](err); ok {
		return e.Code
	}
	return CodeInternal
}
```

```go
// internal/handler/errors.go
func httpStatus(err error) int {
	switch apperrors.CodeOf(err) {
	case apperrors.CodeNotFound:
		return http.StatusNotFound
	case apperrors.CodeInvalidArg:
		return http.StatusBadRequest
	case apperrors.CodeUnauthorized:
		return http.StatusUnauthorized
	case apperrors.CodeConflict:
		return http.StatusConflict
	default:
		return http.StatusInternalServerError
	}
}
```

## 2. Concurrency & Goroutine Safety

### 2.1 No Orphan Goroutines
Every `go` statement must have:
1. **A stop signal**: exits on `<-ctx.Done()`, channel close, or finite work.
2. **An owner that waits**: joined via `sync.WaitGroup`, `errgroup.Group`, or a done channel before returning or shutting down.

### 2.2 `sync.WaitGroup.Go` (Go 1.25+)
```go
var wg sync.WaitGroup
for _, item := range items {
	wg.Go(func() {
		process(ctx, item)
	})
}
wg.Wait()
```
*(On Go < 1.25, pair `wg.Add(1)` before `go func()` with `defer wg.Done()` inside.)*

### 2.3 Bounded Parallelism with `errgroup`
Use `golang.org/x/sync/errgroup` whenever parallel tasks can fail, and **`SetLimit`** whenever task count scales with input size:

```go
func (s *AggregatorService) FetchDashboard(ctx context.Context, userID string) (*Dashboard, error) {
	g, ctx := errgroup.WithContext(ctx)
	var (
		profile *Profile
		orders  []*Order
	)

	// Disjoint writes synchronized by g.Wait() happens-before; no mutex needed.
	g.Go(func() error {
		p, err := s.users.GetProfile(ctx, userID)
		if err != nil {
			return fmt.Errorf("fetch profile for user %s: %w", userID, err)
		}
		profile = p
		return nil
	})
	g.Go(func() error {
		o, err := s.orders.ListOrders(ctx, userID)
		if err != nil {
			return fmt.Errorf("fetch orders for user %s: %w", userID, err)
		}
		orders = o
		return nil
	})
	if err := g.Wait(); err != nil {
		return nil, err
	}
	return &Dashboard{Profile: profile, Orders: orders}, nil
}

func (s *Service) EnrichAll(ctx context.Context, ids []string) ([]*Item, error) {
	g, ctx := errgroup.WithContext(ctx)
	g.SetLimit(8) // Cap concurrent downstream calls.

	results := make([]*Item, len(ids))
	for i, id := range ids {
		g.Go(func() error {
			item, err := s.client.Get(ctx, id)
			if err != nil {
				return fmt.Errorf("enrich item %s: %w", id, err)
			}
			results[i] = item
			return nil
		})
	}
	if err := g.Wait(); err != nil {
		return nil, err
	}
	return results, nil
}
```

### 2.4 Long-Running Workers: Per-Job Panic Isolation
Recover **per job**, not per goroutine—a goroutine-level `recover` permanently kills that worker after one panic:

```go
func RunWorkers(ctx context.Context, n int, jobs <-chan Job) {
	var wg sync.WaitGroup
	for range n {
		wg.Go(func() {
			for {
				select {
				case <-ctx.Done():
					return
				case job, ok := <-jobs:
					if !ok {
						return
					}
					processSafely(ctx, job)
				}
			}
		})
	}
	wg.Wait()
}

func processSafely(ctx context.Context, job Job) {
	defer func() {
		if r := recover(); r != nil {
			slog.ErrorContext(ctx, "job panicked",
				"job_id", job.ID,
				"panic", r,
				"stack", string(debug.Stack()),
			)
		}
	}()
	if err := processJob(ctx, job); err != nil {
		slog.ErrorContext(ctx, "job failed", "job_id", job.ID, "error", err)
	}
}
```

*(Note: `net/http` already recovers handler panics; add recovery middleware only for structured logging or custom 500 responses.)*

### 2.5 Channel Ownership
1. **Sender closes**: only the single sender closes a channel (with multiple senders, close after `wg.Wait()`). Receivers never close.
2. Use `chan struct{}` for pure signals.
3. Guard blocking sends/receives in goroutines with `select` on `ctx.Done()`.
4. Default to unbuffered channels; document the reason for any buffer size.

### 2.6 Shared State
- Keep `sync.Mutex` / `sync.RWMutex` critical sections short; pass structs containing mutexes by pointer (`go vet` copylocks).
- Use typed atomics (`atomic.Int64`, `atomic.Bool`, `atomic.Pointer[T]`) for simple counters/flags.
- See [modern_go.md](./modern_go.md) for `sync.OnceValue`, `context.AfterFunc`, and `context.WithoutCancel`.
- Treat any `go test -race` report as a real bug, never a flake.
