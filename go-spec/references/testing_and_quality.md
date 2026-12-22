# Testing & Quality Patterns

## 1. Table-Driven Tests
Use table-driven tests when multiple cases share structure; skip the boilerplate for a single straightforward case. Call `t.Parallel()` where tests don't share global state, use `t.Context()` (Go 1.24+), and omit `tt := tt` (Go 1.22+).

See [templates/standard_table_test.go](../templates/standard_table_test.go) for the canonical parallel table-driven test skeleton using a lightweight function-backed fake and `errors.Is`.

## 2. Assertions (`assert` vs `require`)
Match the repo's existing test library (stdlib `testing` or `stretchr/testify`). With `testify`:
- **`require.*`**: preconditions whose failure makes subsequent assertions meaningless or panicky (e.g., `require.NoError(t, err)`, `require.NotNil(t, got)`).
- **`assert.*`**: value comparisons where collecting all mismatches in one run is helpful (e.g., `assert.Equal(t, want, got)`).

## 3. Fakes & Test Doubles
- **Don't mock what you don't own**: declare a narrow consumer-side interface ([idiomatic_go_best_practices.md](./idiomatic_go_best_practices.md#1-interfaces--zero-values)) rather than mocking stdlib/third-party concrete types.
- **Prefer small in-memory or function-backed fakes** over generated mock expectations (see [standard_table_test.go](../templates/standard_table_test.go)).

## 4. Concurrency & Time Testing (`synctest`, Go 1.25+)
Avoid wall-clock `time.Sleep` in concurrency tests. Use `testing/synctest` for fast, deterministic synthetic time:

```go
func TestRateLimiter(t *testing.T) {
	synctest.Test(t, func(t *testing.T) {
		limiter := NewRateLimiter(100 * time.Millisecond)
		require.True(t, limiter.Allow())
		require.False(t, limiter.Allow())

		time.Sleep(100 * time.Millisecond) // Advances synthetic bubble time immediately.
		synctest.Wait()
		assert.True(t, limiter.Allow())
	})
}
```

## 5. Benchmarks (`b.Loop()`, Go 1.24+)
Use `for b.Loop()` instead of `for i := 0; i < b.N; i++`; it handles timer reset and prevents dead-code elimination automatically (no `b.ResetTimer()` needed before it):

```go
func BenchmarkHashToken(b *testing.B) {
	token := []byte("example-token-payload")
	for b.Loop() {
		_ = HashToken(token)
	}
}
```

## 6. Fuzzing (`testing.F`)
High-value for parsers, decoders, serialization, crypto, and untrusted input handlers:

```go
func FuzzParseJSONConfig(f *testing.F) {
	f.Add([]byte(`{"host":"localhost","port":8080}`))
	f.Add([]byte(`{}`))
	f.Add([]byte(`invalid json`))

	f.Fuzz(func(t *testing.T, data []byte) {
		cfg, err := ParseConfig(data)
		if err != nil {
			return // Errors are expected; panics are bugs.
		}
		if cfg == nil {
			t.Errorf("expected non-nil config when err is nil")
		}
	})
}
```

## 7. Verification Pipeline
Run the checks available in the repo; see [SKILL.md](../SKILL.md#verification) and [templates/Makefile](../templates/Makefile) (`make check`).
