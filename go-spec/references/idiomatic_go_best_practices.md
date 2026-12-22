# Idiomatic Go & Pitfall Prevention

## 1. Interfaces & Zero Values
- **Accept interfaces, return structs**: accept the minimal interface needed; return concrete types so callers aren't locked into premature abstractions.
- **Consumer-defined**: don't define an interface for a single local concrete type—declare small (1–2 method) interfaces where they're consumed (mocking, replacement, or DDD ports).
- **Useful zero values**: design structs to work safely at zero value where feasible (e.g., `type SafeCounter struct { mu sync.Mutex; count int }` with pointer receivers).

## 2. Naming & Packages
- **Initialisms**: keep consistent casing (`userID`, `appURL`, `httpServer`, `parseJSON`, `ipAddress` — not `userId`, `HttpServer`, `parseJson`).
- **Avoid stuttering**: `user.Service`, `config.Loader`, `db.Connection` (not `user.UserService`).
- **Packages**: lowercase, singular, concise, no underscores/hyphens. Avoid catch-all names (`util`, `utils`, `common`, `helper`, `shared`); name by responsibility (e.g., `httpx`, `stringx`, `crypto`, `hash`).

## 3. Resource Leaks & Security Pitfalls

### 3.1 HTTP Clients & Response Bodies
Never use zero-timeout `http.DefaultClient` / `http.Client{}`. Always set a timeout, drain the body to `io.Discard` (for connection reuse), and close it:

```go
client := &http.Client{Timeout: 10 * time.Second}
resp, err := client.Do(req)
if err != nil {
	return err
}
defer func() {
	_, _ = io.Copy(io.Discard, resp.Body)
	_ = resp.Body.Close()
}()
```

### 3.2 SQL Rows, Transactions & Pool Tuning
Always close rows and check `rows.Err()`; always `defer tx.Rollback()` right after `BeginTx` (safe no-op after `Commit()`):

```go
rows, err := db.QueryContext(ctx, "SELECT id, name FROM users WHERE age > $1", age)
if err != nil {
	return err
}
defer func() { _ = rows.Close() }()
for rows.Next() {
	if err := rows.Scan(&id, &name); err != nil {
		return err
	}
}
if err := rows.Err(); err != nil {
	return fmt.Errorf("iterate rows: %w", err)
}
```

```go
tx, err := db.BeginTx(ctx, &sql.TxOptions{Isolation: sql.LevelReadCommitted})
if err != nil {
	return fmt.Errorf("begin tx: %w", err)
}
defer func() { _ = tx.Rollback() }()
if err := execStatements(ctx, tx); err != nil {
	return err
}
return tx.Commit()
```

Tune `*sql.DB` (defaults are unlimited open conns, 2 idle):
```go
db.SetMaxOpenConns(25)
db.SetMaxIdleConns(25)
db.SetConnMaxLifetime(5 * time.Minute)
db.SetConnMaxIdleTime(1 * time.Minute)
```

### 3.3 `defer` Inside Loops
`defer` runs when the enclosing function returns, not at loop-iteration end. Extract a helper per iteration so file descriptors and locks release promptly:

```go
for _, filename := range files {
	if err := processFile(filename); err != nil {
		slog.Warn("process file failed", "file", filename, "error", err)
	}
}

func processFile(name string) error {
	f, err := os.Open(name)
	if err != nil {
		return fmt.Errorf("open %s: %w", name, err)
	}
	defer func() { _ = f.Close() }()
	return process(f)
}
```

### 3.4 Subslice Pinning Large Backing Arrays
A small subslice keeps the entire backing array alive. Copy when retaining a tiny portion of a large buffer:

```go
func GetHeader(hugeData []byte) []byte {
	header := make([]byte, 10)
	copy(header, hugeData[:10])
	return header
}
```

### 3.5 Copying Mutexes
Always use pointer receivers on structs containing `sync.Mutex`/`sync.RWMutex` (`go vet` copylocks flags value receivers).

### 3.6 Path Traversal Confinement (`os.Root`, Go 1.24+)
Use `os.OpenRoot` instead of `filepath.Join` for untrusted relative paths:

```go
root, err := os.OpenRoot("/var/app/data")
if err != nil {
	return err
}
defer func() { _ = root.Close() }()

f, err := root.Open(userInputFilename)
if err != nil {
	return fmt.Errorf("open confined file: %w", err)
}
defer func() { _ = f.Close() }()
```

### 3.7 Timers & Tickers
- Prefer `time.NewTicker` + `defer ticker.Stop()` over `time.Tick` for explicit lifecycle cleanup (required to avoid leaks on Go < 1.23).
- Note: Go 1.23+ garbage-collects unreferenced `time.Timer` and `time.Ticker` channels, so `time.After` inside a loop no longer leaks until expiry on Go 1.23+. On hot loops, reusing a `time.NewTimer` still avoids per-iteration allocations.

## 4. Manual Constructor Wiring (DI)
Wire repositories → services → handlers explicitly in `NewApp` / `main` (no reflection DI containers needed):

```go
func NewApp(db *sql.DB, rdb *redis.Client) *App {
	userRepo := repository.NewUserPostgres(db)
	orderRepo := repository.NewOrderPostgres(db)

	userService := service.NewUserService(userRepo)
	orderService := service.NewOrderService(orderRepo, userRepo)

	return &App{
		userHandler:  handler.NewUserHandler(userService),
		orderHandler: handler.NewOrderHandler(orderService),
	}
}
```

## 5. Logging (`slog`)
Do not pass `*slog.Logger` as function arguments or struct fields in your own packages—configure `slog.SetDefault()` once at startup and call `slog.*Context(ctx, ...)` with `"key", val` pairs directly. See [logging_and_observability.md](./logging_and_observability.md) for full rules, `logctx.Handler`, and the third-party API exception.
