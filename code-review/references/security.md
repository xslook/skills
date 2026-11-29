# Security Reference

**Load when**: Reviewing authentication, authorization, multi-tenant data access, external/user input handling, database/shell/HTML/template sinks, network requests, cryptography, secrets, file handling, dependencies, or infrastructure/IAM configs.

Think in **trust boundaries**: trace every piece of attacker-controlled data (HTTP params, headers, cookies, request bodies, filenames, webhook payloads, URLs, DB records written by other users, environment/CI metadata) from **source** to **sensitive sink**.

---

## 1. Authentication, Authorization & Tenant Isolation

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| Endpoint/resolver fetches record by client-supplied ID (`id`, `orderId`) without scoping to caller/tenant | **IDOR / BOLA**: Any authenticated user can read, modify, or delete another user's or tenant's data | Enforce authorization on every resource access (`WHERE id = ? AND tenant_id = ?` or explicit policy check). |
| Authz checked only in UI/frontend or omitted on newly added/internal admin endpoints | **Broken Function-Level Authz**: Direct API calls bypass UI restrictions and escalate privileges | Enforce default-deny server-side authn/authz middleware or policy checks on every endpoint/RPC. |
| Role/permission/tenant ID read from client payload, query param, or unverified header/JWT claims | Privilege escalation or cross-tenant impersonation | Derive identity, roles, and tenant strictly from verified server-side session/token state. |
| JWT verification using `decode()` without signature verification, accepting `alg: none`, or skipping `exp`/`iss`/`aud` | Forged or replayed tokens grant unauthorized access | Verify cryptographic signature against pinned algorithm and trusted key/JWKS; validate standard claims. |
| Session cookies missing `HttpOnly`, `Secure`, `SameSite`, or session ID not rotated after login/privilege change | Session hijacking (via XSS/MITM) or session fixation | Enforce hardened cookie attributes, rotate session IDs on auth state transitions, and invalidate on logout. |

---

## 2. Injection, Parsing & Trust Boundary Validation

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| String interpolation/concatenation in SQL, NoSQL query objects, LDAP, or GraphQL/ORM raw fragments | **SQL / NoSQL Injection**: Full DB exfiltration, auth bypass, or destructive writes | Use parameterized queries/bound parameters; for dynamic identifiers (`ORDER BY` columns), map against a strict allowlist. |
| Passing untrusted input into shell invocations (`sh -c`, `exec`, `system`, `subprocess(..., shell=True)`) | **OS Command Injection**: Arbitrary remote code execution | Avoid shells; pass explicit argv arrays (`execFile`, `subprocess.run([...], shell=False)`) and validate arguments against allowlists. |
| Unescaped data inserted into HTML, SVG, attributes, `href`/`src`, or template engines (`innerHTML`, `dangerouslySetInnerHTML`, `v-html`) | **XSS / SSTI**: Session theft, unauthorized actions as victim, or server-side RCE | Use auto-escaping context-aware templates; sanitize HTML with a proven sanitizer; validate URL schemes (`http:`, `https:`, `mailto:` only—reject `javascript:`, `data:`). |
| Joining user-controlled paths/filenames directly into filesystem operations or extracting archive entries blindly | **Path Traversal / Zip-Slip**: Arbitrary file read or overwrite outside intended directory | Canonicalize (`realpath`/resolve) and verify the resolved path stays strictly within the base directory prefix; reject `..` and symlinks when untrusted. |
| Deserializing untrusted input with code-executing formats (`pickle`, `yaml.load`, Java serialization, `eval`, `Function`) | Remote code execution on untrusted payload | Use safe data-only parsers (`json`, `yaml.safe_load`) and strict schema validation. |
| Binding raw request bodies directly onto ORM models or deep-merging untrusted objects (`__proto__`, `constructor`) | **Mass Assignment / Prototype Pollution**: Attackers set `isAdmin`, `role`, `price`, or corrupt object prototypes | Explicitly allowlist permitted fields via DTOs/schemas; block prototype keys in merge utilities. |
| Complex nested-quantifier regexes run against untrusted input without length limits | **ReDoS**: CPU lockup / denial of service from a single crafted string | Bound input lengths and simplify regexes to linear-time patterns (or use RE2 / non-backtracking engines). |
| Unvalidated redirect URLs (`?next=...`, `returnTo`) | **Open Redirect**: Phishing and OAuth token theft | Allow only relative paths starting with a single `/` (not `//`) or strict origin allowlists. |

---

## 3. Network, Webhook & Abuse Protections

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| Server-side HTTP fetches to user-supplied URLs (webhooks, avatars, link previews, PDF renderers) | **SSRF**: Access to cloud metadata (`169.254.169.254`), internal admin services, or port scanning | Restrict schemes/ports, resolve DNS and block private/loopback/link-local/metadata IP ranges (including across HTTP redirects!), and enforce timeouts + max response size. |
| `Access-Control-Allow-Origin: *` combined with `Access-Control-Allow-Credentials: true`, or blindly reflecting `Origin` header | Cross-origin credentialed data theft | Maintain an explicit allowlist of trusted origins; never reflect arbitrary origins with credentials. |
| State-changing endpoints authenticated solely via cookies without CSRF protection | **CSRF**: Malicious third-party site triggers actions as logged-in user | Verify anti-CSRF tokens or `SameSite=Lax/Strict` + custom header/origin verification. |
| Webhook handlers accepting payloads without HMAC signature verification or timestamp freshness check | Forged billing/auth events or replay attacks | Verify signature over raw request bytes with constant-time compare and reject stale timestamps. |
| Unbounded file uploads, GraphQL query depth, decompression (zip bombs), or expensive unauthenticated endpoints | **DoS / Resource Exhaustion**: Disk/memory/CPU exhaustion or brute-force credential stuffing | Enforce request body size limits, decompressed size caps, pagination ceilings, and rate limiting on auth/expensive routes. |

---

## 4. Secrets, Cryptography & Sensitive Data Exposure

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| Hardcoded API keys, tokens, private keys, DB passwords, or default fallback secrets (`secret \|\| "dev-secret"`) | Credential compromise via repo history or trivial forgery in prod if env var is unset | Load from secret manager/env; **fail closed** at startup if required production secrets are absent. |
| Logging, tracing, error responses, or URL query strings containing passwords, tokens, API keys, or PII | Credential leakage in log aggregators, browser history, proxy logs, or client error payloads | Redact sensitive headers/fields centrally; pass tokens in headers/bodies (never query params); return sanitized errors externally. |
| Non-cryptographic RNG (`Math.random`, `rand`) for tokens, reset links, session IDs, or nonces | Predictable tokens enable account takeover | Require CSPRNG (`crypto.randomBytes`, `secrets`, `crypto/rand`) with sufficient entropy (≥ 128 bits). |
| Plain hashes (`MD5`, `SHA-1`, unsalted `SHA-256`) for passwords, or broken ciphers (`ECB`, static IV/nonce, `DES`/`RC4`) | Rapid offline password cracking or plaintext recovery | Use Argon2id / bcrypt / scrypt for passwords; use authenticated encryption (AES-GCM / ChaCha20-Poly1305) with unique nonces via standard libraries. |
| Standard `==` / `===` comparing HMACs, API keys, or secret tokens | Timing side-channel allows gradual secret recovery | Use constant-time comparison (`crypto.timingSafeEqual`, `hmac.compare_digest`, `subtle.ConstantTimeCompare`). |
| Disabled TLS certificate verification (`InsecureSkipVerify: true`, `verify=False`, `NODE_TLS_REJECT_UNAUTHORIZED=0`) | Man-in-the-middle interception of credentials and data | Never ship disabled TLS verification in production paths. |

---

## 5. Supply Chain, Permissions & Configuration Security

| Red Flag / Smell | Concrete Impact | What to Verify / Fix |
| :--- | :--- | :--- |
| Overly broad IAM/RBAC (`*:*`), world-writable permissions (`0777`), or container running as `root` unnecessarily | Lateral movement and full host/account compromise on breach | Apply least privilege to IAM roles, DB users, file modes, and container users. |
| Debug flags, stack traces, introspection, or admin/seed endpoints enabled by default | Sensitive internal schema/env disclosure or unauthenticated takeover | Default to secure production posture; gate dev-only features behind explicit non-prod flags. |
| Newly added dependencies that are unmaintained, typosquatted, unpinned, or overly privileged for a trivial utility | Supply-chain compromise or unexpected transitive vulnerabilities | Question heavy/obscure dependencies for simple tasks; ensure lockfiles/hashes are updated cleanly. |

---

## False-Positive Guardrails (Do Not Flag)

- **Verify the trust boundary first**: Do not flag SQL/path/shell construction as injection if inputs are compile-time constants or strictly validated enums—unless the helper invites future misuse as a public API.
- **Check upstream middleware/frameworks**: Authn, CSRF, rate limiting, and output escaping are often enforced globally via router middleware, framework templates, or API gateways. Verify those layers before raising a `Blocker`.
- **Distinguish threat realism**: Rate severity by exploitability and blast radius (e.g., an authenticated SSRF to cloud metadata is `Blocker`; a missing defense-in-depth header on an internal CLI tool is `Minor` or out of scope).
