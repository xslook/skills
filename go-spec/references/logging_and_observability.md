# Logging & Observability

## 1. Structured Logging (`log/slog`)

### Core Rules
1. **Structured only**: pass key-value pairs, never `fmt.Sprintf` strings.
2. **Context-aware**: use `slog.InfoContext(ctx, ...)`, `slog.ErrorContext(ctx, ...)` whenever `ctx` is in scope so handlers extract `trace_id`/`request_id`.
3. **Levels**: `DEBUG` (local diagnostics), `INFO` (lifecycle checkpoints), `WARN` (recoverable degradation/retries), `ERROR` (failed request/job logged once at the handling boundary—see [SKILL.md](../SKILL.md)).
4. **Global `slog` (no logger passing)**: configure once via `slog.SetDefault()` in `main` and call package-level `slog.*Context` directly. Do not pass `*slog.Logger` as arguments or struct fields in your own packages (third-party APIs requiring one are fine).
5. **Key-value pairs over `slog.Attr`**: prefer `"key", val` over `slog.String`/`slog.Int`/`slog.Any` (matches `sloglint` `kv-only: true` in [golangci.yml](../templates/golangci.yml)). Don't mix `slog.Attr` and key-value pairs in one call.
6. **Static messages, `snake_case` keys, `"error", err`**: keep messages constant; put dynamic values in `snake_case` pairs and always use `"error"` for errors.
7. **Multiple outputs (Go 1.26+)**: use `slog.NewMultiHandler(h1, h2)` instead of hand-rolling a fan-out handler.

### Trace/Request ID Handler
```go
// Package logctx enriches slog records with request-scoped identifiers.
package logctx

import (
	"context"
	"log/slog"
)

type ctxKey int

const (
	traceIDKey ctxKey = iota
	requestIDKey
)

// WithTraceID returns a copy of ctx carrying the trace ID.
func WithTraceID(ctx context.Context, id string) context.Context {
	return context.WithValue(ctx, traceIDKey, id)
}

// WithRequestID returns a copy of ctx carrying the request ID.
func WithRequestID(ctx context.Context, id string) context.Context {
	return context.WithValue(ctx, requestIDKey, id)
}

// Handler adds trace_id and request_id from ctx to each record.
type Handler struct{ inner slog.Handler }

func NewHandler(inner slog.Handler) *Handler             { return &Handler{inner: inner} }
func (h *Handler) Enabled(ctx context.Context, l slog.Level) bool { return h.inner.Enabled(ctx, l) }

func (h *Handler) Handle(ctx context.Context, r slog.Record) error {
	if id, ok := ctx.Value(traceIDKey).(string); ok && id != "" {
		r.Add("trace_id", id)
	}
	if id, ok := ctx.Value(requestIDKey).(string); ok && id != "" {
		r.Add("request_id", id)
	}
	return h.inner.Handle(ctx, r)
}

// WithAttrs and WithGroup must re-wrap; embedding slog.Handler would silently
// drop trace_id/request_id on derived loggers created via slog.With(...).
func (h *Handler) WithAttrs(attrs []slog.Attr) slog.Handler { return &Handler{inner: h.inner.WithAttrs(attrs)} }
func (h *Handler) WithGroup(name string) slog.Handler       { return &Handler{inner: h.inner.WithGroup(name)} }
```

Setup in `main` and `RequestID` middleware:
```go
slog.SetDefault(slog.New(logctx.NewHandler(
	slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{Level: slog.LevelInfo}),
)))

func RequestID(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		id := r.Header.Get("X-Request-ID")
		if id == "" || len(id) > 64 { // Bound client-supplied value to prevent log bloating/forging.
			id = rand.Text() // crypto/rand, Go 1.24+
		}
		w.Header().Set("X-Request-ID", id)
		next.ServeHTTP(w, r.WithContext(logctx.WithRequestID(r.Context(), id)))
	})
}
```

- Use `slog.LevelVar` as `HandlerOptions.Level` if runtime level toggling is needed.
- **Testing note**: parallel tests share `slog.Default()`. Assert on errors and behavior, not logs. If a test must inspect logs, omit `t.Parallel()` and restore the prior default in `t.Cleanup`.

### Good vs Bad
```go
// Bad: sprintf, missing ctx, log-and-return, secrets
slog.Info(fmt.Sprintf("user %d order %s", userID, orderID))
slog.Error("query db", "err", err)
slog.InfoContext(ctx, "login", "user", u, "password", pwd, "token", tok)

// Good: handle & log once at the boundary with key-value pairs
if err := svc.CreateOrder(ctx, req); err != nil {
	slog.ErrorContext(ctx, "handle create order", "error", err, "order_id", req.OrderID)
	http.Error(w, "internal server error", http.StatusInternalServerError)
	return
}
```

## 2. RED Metrics (Prometheus)
Expose **Rate**, **Errors**, and **Duration** on HTTP endpoints using `r.Pattern` (never `r.URL.Path`, which explodes cardinality):

```go
var (
	httpRequestsTotal = promauto.NewCounterVec(
		prometheus.CounterOpts{Name: "http_requests_total", Help: "Total HTTP requests."},
		[]string{"method", "path", "status"},
	)
	httpRequestDuration = promauto.NewHistogramVec(
		prometheus.HistogramOpts{Name: "http_request_duration_seconds", Help: "HTTP request latency (s).", Buckets: prometheus.DefBuckets},
		[]string{"method", "path"},
	)
)

type statusRecorder struct {
	http.ResponseWriter
	statusCode int
}

func (rec *statusRecorder) WriteHeader(code int) {
	rec.statusCode = code
	rec.ResponseWriter.WriteHeader(code)
}

// Unwrap lets http.ResponseController reach Flush/deadlines/hijack.
func (rec *statusRecorder) Unwrap() http.ResponseWriter { return rec.ResponseWriter }

// MetricsMiddleware must wrap ServeMux directly; intermediate r.WithContext copies
// prevent this outer request from seeing the r.Pattern populated by ServeMux.
func MetricsMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()
		rec := &statusRecorder{ResponseWriter: w, statusCode: http.StatusOK}
		next.ServeHTTP(rec, r)

		route := r.Pattern // Go 1.23+
		if route == "" {
			route = "unmatched"
		}
		httpRequestsTotal.WithLabelValues(r.Method, route, strconv.Itoa(rec.statusCode)).Inc()
		httpRequestDuration.WithLabelValues(r.Method, route).Observe(time.Since(start).Seconds())
	})
}
```

## 3. Distributed Tracing (OpenTelemetry — Opt-In Only)
Only add OpenTelemetry when explicitly requested; default observability is `slog` + RED metrics. When requested:

```go
var tracer = otel.Tracer("order-service")

func (s *OrderService) ProcessOrder(ctx context.Context, orderID string) (err error) {
	ctx, span := tracer.Start(ctx, "OrderService.ProcessOrder")
	defer func() {
		if err != nil {
			span.RecordError(err)
			span.SetStatus(codes.Error, err.Error())
		}
		span.End()
	}()
	span.SetAttributes(attribute.String("order.id", orderID))
	return s.repo.UpdateOrderStatus(ctx, orderID, "PROCESSING")
}
```

## 4. Health Probes (Liveness vs Readiness)
- **`GET /healthz/live`**: returns `200 OK` if the server responds. Never ping DBs/dependencies here (prevents cascading restarts).
- **`GET /healthz/ready`**: pings core dependencies and returns `503` on failure **or as soon as shutdown starts** so load balancers stop routing traffic before `srv.Shutdown`.

```go
type Pinger interface{ PingContext(ctx context.Context) error }

type Health struct {
	deps     map[string]Pinger
	draining atomic.Bool
}

func NewHealth(deps map[string]Pinger) *Health { return &Health{deps: deps} }
func (h *Health) StartDraining()               { h.draining.Store(true) }

func (h *Health) Register(mux *http.ServeMux) {
	mux.HandleFunc("GET /healthz/live", func(w http.ResponseWriter, r *http.Request) {
		writeStatus(w, r, http.StatusOK, map[string]string{"status": "alive"})
	})
	mux.HandleFunc("GET /healthz/ready", func(w http.ResponseWriter, r *http.Request) {
		if h.draining.Load() {
			writeStatus(w, r, http.StatusServiceUnavailable, map[string]string{"status": "draining"})
			return
		}
		ctx, cancel := context.WithTimeout(r.Context(), 2*time.Second)
		defer cancel()
		for name, dep := range h.deps {
			if err := dep.PingContext(ctx); err != nil {
				slog.WarnContext(ctx, "readiness check failed", "dependency", name, "error", err)
				writeStatus(w, r, http.StatusServiceUnavailable, map[string]string{"status": "unready", "dependency": name})
				return
			}
		}
		writeStatus(w, r, http.StatusOK, map[string]string{"status": "ready"})
	})
}

func writeStatus(w http.ResponseWriter, r *http.Request, code int, body map[string]string) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(code)
	if err := json.NewEncoder(w).Encode(body); err != nil {
		slog.DebugContext(r.Context(), "write health response", "error", err)
	}
}
```
