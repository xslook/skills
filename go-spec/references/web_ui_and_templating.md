# Web UI, Templates & Security

> [!NOTE]
> Use this guide with `templates/web/` for lightweight single-binary Go `html/template` web apps. For full `shadcn/ui` admin dashboards with OKLCH tokens, Custom Elements, and `X-Fragment` partial swaps, use the `web-dashboard` skill instead.

## 1. Architecture & Templates
- **Zero JS build toolchain**: native HTML5, pure CSS custom properties, and vanilla JS (`fetch()`, `CustomEvent`, `<dialog>`).
- **Single binary**: embed `templates/` and `static/` via `//go:embed templates static` (omitting `/*` includes nested files except `.` / `_` prefixed). Serve from disk in dev for reload and `fs.Sub(embeddedAssets, "static")` + `http.FileServerFS` in prod.
- **Per-page cloning**: parse `templates/layouts/*.html` and `templates/partials/*.html` into a base template, then call `base.Clone()` for each page file so `{{define "content"}}` blocks never collide.
- **Buffered rendering**: execute templates into a `bytes.Buffer` before calling `w.WriteHeader(status)` so template errors don't emit partial 200 responses.

Canonical runnable starter files (don't duplicate verbatim—adapt directly):
- [templates/web/embed_server.go](../templates/web/embed_server.go) — `//go:embed`, per-page cloning, routes, `CrossOriginProtection`, CSP nonces, sessions, graceful shutdown.
- [templates/web/base_layout.html](../templates/web/base_layout.html) — layout shell, pre-paint theme init, delegated `data-action` click handler, `Toast`, and `API` fetch wrapper.
- [templates/web/shadcn_tokens.css](../templates/web/shadcn_tokens.css) — HSL tokens (light `:root` & `.dark`) and core component classes (`.btn`, `.card`, `.input`, `.badge`, `.table`, `dialog.dialog`).

## 2. Layout & `FuncMap`
Expected layout under `internal/web/`:
```text
internal/web/
├── assets.go
├── templates/{layouts/base.html, partials/, pages/}
└── static/{css/shadcn.css, js/app.js, img/}
```

Useful `template.FuncMap` helpers:
```go
var TemplateFuncs = template.FuncMap{
	"formatDate": func(t time.Time) string { return t.Format(time.DateTime) },
	"toJSON": func(v any) (string, error) {
		b, err := json.Marshal(v)
		if err != nil {
			return "", fmt.Errorf("marshal json: %w", err)
		}
		return string(b), nil
	},
	"hasRole": func(userRole, targetRole string) bool {
		return userRole == targetRole || userRole == "admin"
	},
	"dict": func(values ...any) (map[string]any, error) {
		if len(values)%2 != 0 {
			return nil, errors.New("invalid dict call")
		}
		m := make(map[string]any, len(values)/2)
		for i := 0; i < len(values); i += 2 {
			k, ok := values[i].(string)
			if !ok {
				return nil, errors.New("dict keys must be strings")
			}
			m[k] = values[i+1]
		}
		return m, nil
	},
}
```

## 3. Vanilla JS & `<dialog>` Pattern
- Avoid inline `onclick=`/`onsubmit=` (blocked by strict CSP). Bind interactions via delegated `data-action` attributes or `addEventListener` inside `<script nonce="{{ .Nonce }}">`.
- Use native `<dialog>` (`showModal()` / `close()`), `API.post/get/put/delete`, and `Toast.success/error` (using `textContent`, never `innerHTML` for untrusted strings).

## 4. Auth, Sessions & Security Controls
- **Session cookies**: use the `__Host-` prefix (`HttpOnly: true`, `Secure: true`, `Path: "/"`, no `Domain`, `SameSite: http.SameSiteLaxMode`). Browsers accept `Secure` cookies on `http://localhost`. Always issue a fresh `rand.Text()` token on login to prevent session fixation.
- **CSRF**: on Go 1.25+, wrap the mux with `http.NewCrossOriginProtection().Handler(mux)` (checks `Sec-Fetch-Site` / `Origin`, zero tokens/cookies needed). Fall back to HMAC double-submit or server-bound tokens only for Go < 1.25 or legacy clients.
- **Security headers & CSP nonce**: per-request `nonce := rand.Text()` (`crypto/rand`, Go 1.24+), `Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-<n>'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; object-src 'none'; base-uri 'self'; frame-ancestors 'none'`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`. Omit deprecated `X-XSS-Protection`. Add `Strict-Transport-Security` once HTTPS-only.
- **Passwords & RBAC**: hash passwords with `bcrypt.GenerateFromPassword(..., bcrypt.DefaultCost)` and verify with `bcrypt.CompareHashAndPassword`:
  ```go
  func RequireRoles(roles ...string) func(http.Handler) http.Handler {
  	return func(next http.Handler) http.Handler {
  		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
  			user := UserFromContext(r.Context())
  			if user == nil {
  				http.Redirect(w, r, "/login", http.StatusSeeOther)
  				return
  			}
  			if slices.Contains(roles, user.Role) {
  				next.ServeHTTP(w, r)
  				return
  			}
  			http.Error(w, "Forbidden", http.StatusForbidden)
  		})
  	}
  }
  ```
