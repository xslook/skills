# Documentation & Code Comments

## 1. GoDoc Standards
- Write complete-sentence GoDoc comments starting with the identifier's name for exported packages, types, functions, methods, and meaningful constants/variables.
- Put multi-file package docs in `doc.go` or the package's primary file.
- Add runnable `func ExampleXxx()` tests in `_test.go` for non-trivial public APIs (compiled and verified by `go test`, rendered by pkg.go.dev). Short indented snippets inside doc comments are fine for internal helpers.

```go
// Package auth provides JWT and cookie-based authentication and RBAC middleware.
package auth

// PaymentGateway charges external payment providers.
// Implementations must be idempotent and honor context cancellation.
type PaymentGateway interface {
	// Pay initiates a charge, returning the existing result if already processed.
	Pay(ctx context.Context, req *PaymentRequest) (*PaymentResult, error)
}
```

## 2. In-Block Comments: Explain *Why*, Not Syntax
Never narrate obvious code (`// acquire lock`, `// loop through users`). Document constraints, concurrency invariants, buffer sizing rationale, defensive guards, and trade-offs:

```go
// Snapshot under RLock to avoid racing the background refresh worker.
mu.RLock()
snapshot := slices.Clone(nodes)
mu.RUnlock()

// Reject empty batches: the SQL driver returns an opaque syntax error for empty VALUES.
if len(users) == 0 {
	return apperrors.InvalidArg("users slice cannot be empty", nil)
}

// Buffered (100) to absorb brief webhook bursts without blocking HTTP handlers.
taskQueue := make(chan Task, 100)

// Add jitter to avoid thundering-herd retries when a dependency recovers.
time.Sleep(backoff + rand.N(jitter)) // math/rand/v2 (Go 1.22+)
```

## 3. Standard Directives
- **Deprecation**: start a paragraph with `// Deprecated:` and link the replacement using doc links (`[NewFunc]`):
  ```go
  // Deprecated: Use [QueryUserByIDWithTenant] for tenant isolation and context support.
  func QueryUserByID(id string) (*User, error) { ... }
  ```
- **TODO / BUG**: always include an owner or issue reference: `// TODO(issue-142): replace with Redis limiter.`
