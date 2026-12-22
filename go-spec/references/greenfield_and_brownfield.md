# Greenfield & Brownfield SOP

## 1. Greenfield Scaffolding SOP

### Stage 1: Module & Tooling
1. Initialize the module targeting a supported Go release (latest two):
   ```bash
   go mod init <module-path>
   go mod edit -go=1.26
   ```
2. Pin developer tools natively in `go.mod` (Go 1.24+ `tool` directive; no `tools.go`):
   ```bash
   go get -tool golang.org/x/vuln/cmd/govulncheck@latest
   go tool govulncheck ./...
   ```
3. Copy [golangci.yml](../templates/golangci.yml) (as `.golangci.yml`), [Makefile](../templates/Makefile), and add `.gitignore` entries (`bin/`, `.env`, `coverage.out`).

### Stage 2: Bottom-Up Build Order
1. **Domain entities & errors** → 2. **Consumer interfaces** → 3. **Use cases / services + unit tests** → 4. **Persistence & transport adapters** → 5. **Manual DI & startup in `main.go`**.

### Stage 3: Server Startup & Graceful Shutdown
Keep `main()` limited to logging setup and converting `run()`'s error into an exit code so all `defer` cleanups execute:

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"log/slog"
	"net/http"
	"os"
	"os/signal"
	"sync"
	"syscall"
	"time"
)

func main() {
	slog.SetDefault(slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{Level: slog.LevelInfo})))
	if err := run(); err != nil {
		slog.Error("application exited with error", "error", err)
		os.Exit(1) // Sole os.Exit so all defers in run() execute.
	}
}

func run() error {
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()

	// Load config and open DB pools here, each with `defer x.Close()`.
	health := NewHealth(nil) // See logging_and_observability.md §4.

	mux := http.NewServeMux()
	health.Register(mux)
	// Wire repos -> services -> handlers and register routes here.

	srv := &http.Server{
		Addr:              ":8080",
		Handler:           mux,
		ReadHeaderTimeout: 5 * time.Second, // Slowloris protection (gosec G112)
		ReadTimeout:       10 * time.Second,
		WriteTimeout:      15 * time.Second,
		IdleTimeout:       120 * time.Second,
	}

	errCh := make(chan error, 1)
	var serverWg sync.WaitGroup
	serverWg.Go(func() {
		slog.InfoContext(ctx, "server starting", "addr", srv.Addr)
		if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
			errCh <- err
		}
		close(errCh)
	})

	select {
	case err := <-errCh:
		if err != nil {
			return fmt.Errorf("listen: %w", err)
		}
	case <-ctx.Done():
	}

	// Fail readiness first so load balancers stop routing traffic before draining.
	slog.InfoContext(ctx, "shutdown signal received, draining")
	health.StartDraining()
	time.Sleep(3 * time.Second) // Tune to readiness-probe interval; 0 outside Kubernetes.

	shutdownCtx, cancel := context.WithTimeout(context.WithoutCancel(ctx), 10*time.Second)
	defer cancel()
	if err := srv.Shutdown(shutdownCtx); err != nil {
		return fmt.Errorf("graceful shutdown: %w", err)
	}
	serverWg.Wait() // Ensure ListenAndServe goroutine exits cleanly.
	slog.InfoContext(ctx, "server exited cleanly")
	return nil
}
```

*(With multiple long-running components—HTTP server, workers, consumers—run them under one `errgroup.WithContext(ctx)` so the first failure cancels the rest.)*

## 2. Brownfield Modification SOP

Core rule: **Consistency first, minimal blast radius.**

### Step 1: Inspect Before Writing Code
1. **Go version & tooling**: read `go` / `toolchain` in `go.mod` ([modern_go.md](./modern_go.md)) and reuse existing `.golangci.yml`, `Makefile`/`Taskfile`, and CI scripts. Suggest Go version bumps separately.
2. **Logging**: inherit existing logger (`slog`, `zap`, `zerolog`, `log`); never introduce a second logging library.
3. **Errors**: match existing pattern (`fmt.Errorf("%w")`, custom error structs, `pkg/errors`).
4. **Architecture**: follow existing layering and mirror adjacent endpoints/services.
5. **Testing**: match existing framework (`testing`, `testify`, `ginkgo`, `gomock`).

### Step 2: Preserve Backward Compatibility
Don't break exported signatures directly:
- **Functional Options** for extensible constructors:
  ```go
  type Option func(*ClientConfig)
  func WithTimeout(d time.Duration) Option { return func(c *ClientConfig) { c.Timeout = d } }

  func NewClient(addr string, opts ...Option) *Client {
  	cfg := &ClientConfig{Timeout: 5 * time.Second, MaxRetries: 3}
  	for _, opt := range opts {
  		opt(cfg)
  	}
  	return &Client{addr: addr, cfg: cfg}
  }
  ```
- **Context-aware variant + deprecation**:
  ```go
  // Deprecated: Use [DoSomethingWithContext] instead.
  func DoSomething(param string) error {
  	return DoSomethingWithContext(context.Background(), param)
  }

  func DoSomethingWithContext(ctx context.Context, param string) error { return nil }
  ```

### Step 3: Verify
Add table-driven tests for new logic and run the repo's verification checks (see [SKILL.md](../SKILL.md#verification) / [Makefile](../templates/Makefile)).
