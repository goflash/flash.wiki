# Flash — Philosophy, Rules, and Roadmap

## 1) Philosophy: what Flash **is**

* **Standard‑library first.** Flash is 100% `net/http`: fully compatible with the Go ecosystem and easy to interop/mount any `http.Handler`.
* **Minimal, explicit core.** A tiny, composable API that’s easy to learn and hard to misuse. Advanced capabilities live in middlewares and examples.
* **Ergonomics without magic.** Clean context helpers, clear routing and middleware chaining inspired by Gin/Fiber—kept small and predictable. 
* **Production‑ready semantics.** Correct HTTP behavior, security‑minded defaults, graceful shutdown, and interop with common tooling.

## 2) Decision rules: **Core** or **Middlewares repo**?

Use this checklist when proposing/adding functionality:

**Put it in *Core* if** most answers are “yes”:

* It’s a **universal HTTP concern** (applies to the majority of apps).
* It **directly expresses HTTP semantics** or correctness (e.g., conditional requests, headers shaping, request shaping).
* It has **no heavy external dependencies** and exposes a **small configuration surface**.
* It **improves safety** (security headers, trusted proxies) or **interop** (mounting `http.Handler`).
* It fits the **clean, minimal API** and stays within the philosophy above.

**Put it in <https://github.com/goflash/examples> if** any of these apply:

* It integrates **external systems** or standards that evolve independently (OpenTelemetry, Prometheus, Swagger/OpenAPI, Casbin, OAuth/JWT, sessions stores, reverse proxy, websockets/SSE helpers).
* It is **optional and domain‑specific** (auth strategies, specialized rate‑limiters, analytics, API docs).
* It carries **non‑trivial configuration** or extra dependencies.
* There is reasonable diversity in community preferences (choose‑your‑own library).

---

# Prioritized Backlog

**Priorities**

* **P0 — Must‑have for the next stable**: correctness, safety, DX essentials; core polish.
* **P1 — High impact**: ergonomics & widely used middlewares; still small surface.
* **P2 — Ecosystem**: integrations and optional features; primarily in `goflash/middlewares`.

---

## P0 — Core foundations & HTTP correctness

* [ ] **[Trusted Proxies & Real IP (Core — P0)](https://github.com/goflash/flash/issues/27)**
  - **What:** Provide a safe way to determine the client address from `X-Forwarded-For` / `X-Real-IP`, guarded by an allow‑list of trusted proxies.
  - **Why Core:** It’s fundamental HTTP request hygiene behind load balancers/reverse proxies; tiny surface; security‑sensitive.
  - **Precedents:** Chi’s `RealIP` explains trust requirements; widely used across routers. (<https://pkg.go.dev/github.com/go-chi/chi/middleware>)

* [ ] **[Security Headers (baseline set)(Core — P0)](https://github.com/goflash/flash/issues/28)**
  - **What:** Minimal, opt‑in middleware to set sensible defaults (e.g., frame/XFO, nosniff, referrer‑policy, optional CSP passthrough), with overridable config.
  - **Why Core:** Universal safety default; small surface; no external deps.
  - **Precedents:** Echo `Secure`; Fiber `Helmet`; Gin `secure` contrib. (<https://echo.labstack.com/docs/middleware/secure>, <https://docs.gofiber.io/api/middleware/helmet/>)

* [ ] **[Body Size Limit (Core — P0)](https://github.com/goflash/flash/issues/29)**
  - **What:** Middleware to cap request body size with clear responses when exceeded.
  - **Why Core:** Cross‑cutting guardrail; minuscule API; universally needed.
  - **Precedents:** Echo “Body Limit” built‑in; Fiber has equivalent middleware. (<https://echo.labstack.com/docs/category/middleware>)

* [ ] **[Conditional Requests (ETag / If‑None‑Match & Last‑Modified / If‑Modified‑Since) (Core — P0)](https://github.com/goflash/flash/issues/30)**
  - **What:** Helpers to stamp responses and short‑circuit to 304 when validators match; optional weak ETags; safe interaction with static files.
  - **Why Core:** Pure HTTP semantics; small and dependency‑free; reduces unnecessary transfers.
  - **Precedents:** Many frameworks expose ETag utilities (e.g., Fiber ETag). (<https://github.com/pablor21/echo-etag>)

* [ ] **[Cache‑Control Utilities (Core — P0)](https://github.com/goflash/flash/issues/31)**
  - **What:** Small helpers to set `Cache-Control`/`Vary` consistently and avoid misconfiguration (e.g., `no-store`, `private`, max‑age patterns).
  - **Why Core:** HTTP semantics; tiny footprint; improves correctness.
  - **Precedents:** Community middlewares show the pattern (e.g., gin “cachecontrol”). (<https://github.com/gin-gonic/contrib>)

* [ ] **[Core API Freeze & Naming Audit (Core — P0)](https://github.com/goflash/flash/issues/32)**
  - **What:** Finalize v2 naming, context helpers, error hooks, and middleware contracts. Produce a short “Core API reference” in the repo.
  - **Why Core:** Consistency and stability are table stakes.
  - **Precedents:** Current README already frames scope and API; this formalizes it.

* [ ] **[Interop polish (mounting & `http.Handler` composition) (Core — P0)](https://github.com/goflash/flash/issues/33)**
  - **What:** Ensure `Mount`/`HandleHTTP` docs cover edge cases (prefix stripping, 404/405 behavior, OPTIONS).
  - **Why Core:** Interop is central to Flash’s identity.
  - **Precedents:** README highlights mounting and `net/http` compatibility.

* [ ] **[Examples refresh (minimal, real‑world) (Core — P0)](https://github.com/goflash/flash/issues/34)**
  - **What:** Expand small, copy‑pasteable examples (cookies, static, groups, error handling) aligned with “minimal core + optional middlewares”.
  - **Why Core:** Lowers entry barrier and clarifies the philosophy.
  - **Precedents:** Flash references a separate examples repository.

---

## P1 — Ergonomics & widely used capabilities (Core + Middlewares)

* [x] **Request ID** *(Core — P1)*
  **What:** Add a request‑scoped ID header/ctx value; allow passthrough from upstream; configurable header name and generator.
  **Why Core:** Cross‑cutting and tiny; helps trace a request across logs and systems.
  **Precedents:** Echo Request ID; Fiber RequestID; `gin-contrib/requestid`. (<https://echo.labstack.com/docs/middleware/request-id>, <https://docs.gofiber.io/api/middleware/requestid/>, <https://github.com/gin-contrib/requestid>)

* [x] **Timeout** *(Core — P1)*
  **What:** Handler wrapper that enforces a per‑route or global deadline and cancels the request context; configurable error handling.
  **Why Core:** Universal control‑plane concern; conceptually small; relies only on `context`.
  **Precedents:** Echo `Context Timeout`; Chi timeout; Gin timeout contrib. (<https://echo.labstack.com/docs/middleware/context-timeout>, <https://github.com/go-chi/chi/blob/master/middleware/timeout.go>)

* [x] **Recover** *(Core — P1)*
  **What:** Standard panic recovery with safe response and optional hooks.
  **Why Core:** Universal safeguard; tiny, dependency‑free.
  **Precedents:** Built‑in across ecosystems (Echo “Recover”, Chi `Recoverer`). (<https://echo.labstack.com/docs/category/middleware>, <https://pkg.go.dev/github.com/go-chi/chi/middleware>)

* [x] **Request Logger (structured)** *(Core — P1)*
  **What:** Minimal, configurable request/response logger that writes to any logger (`slog`/`zap`/`zerolog`) without prescribing formatting; optional correlation with Request ID.
  **Why Core:** Debuggability baseline; thin seam with pluggable sinks.
  **Precedents:** All major frameworks ship a simple logger middleware.

* [x] **CORS** *(Middlewares — P1)*
  **What:** Highly configurable CORS middleware (origins, methods, headers, credentials, dynamic allow function).
  **Why Middlewares:** Configuration‑heavy; not every app needs it.
  **Precedents:** `gin-contrib/cors`, Echo CORS, Fiber CORS.

* [ ] **[Compression (gzip + optional Brotli) (Middlewares — P1)](https://github.com/goflash/flash/issues/35)**
  - **What:** Response compression with sensible defaults and skippers; optional Brotli as separate module.
  - **Why Middlewares:** Optional, with trade‑offs and extra dependencies.
  - **Precedents:** Gin `gzip` contrib, Echo Gzip, Fiber `compress`, Gin Brotli. (<https://github.com/gin-contrib/gzip>, <https://echo.labstack.com/docs/middleware/gzip>, <https://docs.gofiber.io/api/middleware/compress/>)

* [ ] **[Basic Auth (Middlewares — P1)](https://github.com/goflash/flash/issues/36)**
  - **What:** Simple HTTP Basic authentication gate for internal endpoints, dev tooling, or proxy‑protected routes.
  - **Why Middlewares:** Optional policy decision; encourage more robust auth in apps.
  - **Precedents:** Gin BasicAuth; Echo Basic Auth; Chi BasicAuth. (<https://gin-gonic.com/en/docs/examples/using-basicauth-middleware/>, <https://echo.labstack.com/docs/middleware/basic-auth>, <https://github.com/go-chi/chi/blob/master/middleware/basic_auth.go>)

* [x] **Static file serving (minimal)** *(Core — P1)*
  - **What:** Thin, documented wrapper for serving directories/files and choosing cache headers; avoid bundling template engines.
  - **Why Core:** Relies on `net/http` primitives; small and universal.
  - **Precedents:** Flash README lists static files as a core capability.

* [x] **Validation helpers (bind + validate)** *(Core — P1)*
  - **What:** Keep strict JSON binding with unknown‑fields rejection; ship tiny helpers to integrate with common validation libraries, but don’t embed them.
  - **Why Core:** DX enhancement with small surface; leverages `encoding/json` and interfaces.
  - **Precedents:** Flash README mentions validation helpers and strict binding.
  **Missing**: [ ] Bind form http multipart and other possible bindings.

---

## P2 — Ecosystem integrations & optional features (primarily `goflash/middlewares`)

* [x] **OpenTelemetry (tracing/metrics)** *(Middlewares — P2)*
  - **What:** Out‑of‑core instrumentation middleware with clear hooks to enrich spans and attributes; stay aligned with OTel conventions.
  - **Why Middlewares:** External standard that evolves; many apps prefer custom pipelines.
  - **Precedents:** Gin OpenTelemetry community middleware; issue discussion in Flash to move OTel out of core. (<https://github.com/goflash/flash/issues/14>)

* [ ] **[Prometheus instrumentation (Middlewares — P2)](https://github.com/goflash/flash/issues/37)**
  - **What:** HTTP metrics exporter following Prometheus conventions; route label controls; exemplar support when available.
  - **Why Middlewares:** External tool integration; optional by nature.
  - **Precedents:** Echo ships a Prometheus middleware; many routers offer contribs. (<https://echo.labstack.com/docs/category/middleware>)

* [ ] **[`pprof` exposure (Middlewares — P2)](https://github.com/goflash/flash/issues/38)**
  - **What:** Small adapter that mounts `net/http/pprof` handlers under a configurable prefix.
  - **Why Middlewares:** Operational/diagnostic, not used in all deployments.
  - **Precedents:** Standard `net/http/pprof`; Echo and Fiber provide wrappers. (<https://pkg.go.dev/net/http/pprof>, <https://docs.gofiber.io/api/middleware/pprof/>)

* [ ] **[Reverse proxy / upstream balancer (Middlewares — P2)](https://github.com/goflash/flash/issues/39)**
  - **What:** HTTP/WS reverse proxy with policy hooks (modify request/response, health checks minimal, simple balancing strategies).
  - **Why Middlewares:** Integration/ops feature; heavier config.
  - **Precedents:** Echo Proxy; Fiber Proxy; Gin examples and third‑party middleware. (<https://echo.labstack.com/docs/middleware/proxy>, <https://docs.gofiber.io/api/middleware/proxy/>, <https://github.com/chenhg5/gin-reverseproxy>)

* [x] **[CSRF protection (Middlewares — P2)](https://github.com/goflash/flash/issues/40)**
  - **What:** Token‑based CSRF middleware with cookie/header token strategies and session integration hooks.
  - **Why Middlewares:** Policy‑heavy, interacts with session/cookie design.
  - **Precedents:** Echo CSRF; Fiber CSRF; Gin CSRF packages. (<https://echo.labstack.com/docs/middleware/csrf>, <https://docs.gofiber.io/api/middleware/csrf/>, <https://github.com/utrack/gin-csrf>)

* [x] **Rate limiting** *(Middlewares — P2)*
  - **What:** Pluggable strategies (fixed window, token bucket) with key extractors (IP, header, custom).
  - **Why Middlewares:** Policy trade‑offs and storage choices vary.
  - **Precedents:** Chi `httprate`; Tollbooth; various Gin/Fiber community modules. ([DeepWiki](https://deepwiki.com/labstack/echo/3-middleware)], [docs.gofiber.io](https://docs.gofiber.io/category/-middleware/)])
  - **Partially Done, needs more strategies**: [ ] [Add more strategies to rate limit middleware](https://github.com/goflash/flash/issues/41)

* [x] **Sessions** *(Middlewares — P2)*
  - **What:** Session middleware with pluggable stores (memory, Redis, cookie, etc.), secure cookie flags, and rotation hooks.
  - **Why Middlewares:** Storage/backends vary; optional for many APIs.
  - **Precedents:** Echo “Session”; Gin `gin-contrib/sessions`. ([echo.labstack.com](https://echo.labstack.com/docs/category/middleware)])
  - **Partially Done**: [ ] [Have only in memory session, needs adapters for different storages](https://github.com/goflash/flash/issues/42)

* [ ] **[OpenAPI / Swagger UI (Middlewares — P2)](https://github.com/goflash/flash/issues/43)**
  - **What:** Serve generated OpenAPI docs & UI; conventions for grouping tags and describing errors.
  - **Why Middlewares:** External tooling and preferences differ.
  - **Precedents:** `swaggo` for Gin and Echo; Fiber swagger contrib. ([GitHub](https://github.com/swaggo/gin-swagger)], [docs.gofiber.io](https://docs.gofiber.io/contrib/swagger/)])

* [x] **[WebSockets & SSE utilities (Middlewares — P2)](https://github.com/goflash/flash/issues/44)**
  - **What:** Convenience adaptors and helpers (handshake, upgrade, broadcast patterns; SSE stream helpers).
  - **Why Middlewares:** Optional, library choice varies.
  - **Precedents:** Gorilla WebSocket / `nhooyr/websocket`; SSE libraries and guides. ([GitHub](https://github.com/gorilla/websocket)])

* [ ] **[Content negotiation helpers (Middlewares — P2)](https://github.com/goflash/flash/issues/45)**
  - **What:** Tiny utilities to pick response format based on `Accept` header and route configuration; no templating engines in core.
  - **Why Middlewares:** Optional pattern; keep core minimal.
  - **Precedents:** Frameworks often keep this as middleware or app logic.

* [ ] **[Auth strategies (JWT/OAuth2, Key, Casbin) (Middlewares — P2)](https://github.com/goflash/flash/issues/46)**
  - **What:** Pluggable authentication/authorization middlewares (JWT validation, OAuth2 token verification, RBAC).
  - **Why Middlewares:** Policy‑heavy, many ecosystems.
  - **Precedents:** Echo JWT/Casbin; Chi OAuth packages; numerous Gin contribs. ([echo.labstack.com](https://echo.labstack.com/docs/category/middleware)], [[GoChi Oauth](https://github.com/go-chi/oauth)])

* [ ] **[Decompression (Middlewares — P2)](https://github.com/goflash/flash/issues/47)**
  - **What:** Request body decompression for clients that send gzip/deflate.
  - **Why Middlewares:** Optional feature; explicit opt‑in.
  - **Precedents:** Echo `Decompress` / compression family. ([echo.labstack.com](https://echo.labstack.com/docs/category/middleware)])

---

# Triage & Contribution Rules

1. **Open an issue first** describing: scope, config, failure modes, and why it fits **Core** or **Middlewares** per the rules. Link precedents.
2. **Prefer the smallest viable surface**: a couple of options with sensible defaults.
3. **No external dependencies in Core.** If a feature requires them, it belongs in `goflash/middlewares`.
4. **Interoperability beats invention.** If `net/http` already provides a primitive, wrap it cleanly rather than reinventing. ([[Go Packages](https://pkg.go.dev/net/http/pprof?utm_source=chatgpt.com)][23])
5. **Documentation is part of the task.** Each item should land with a short rationale, configuration table, and one runnable example in the examples repo (no code here in the roadmap). ([[GitHub](https://github.com/goflash/flash)][1])
6. **Naming & API review**: maintainers review for clarity and alignment with the core philosophy before merge. ([[GitHub](https://github.com/goflash/flash)][1])

---

## Appendix: How to decide fast (flow)

* **Is it HTTP semantics / basic safety?** → **Core** candidate.
* **Does it integrate external systems or carry heavy config?** → **Middlewares**.
* **Could different teams reasonably prefer different libraries?** → **Middlewares**.
* **Does it require only tiny, stable helpers?** → **Core** candidate.
* **Is there an existing, well‑known precedent we can mirror?** → Reuse the pattern; link the source in your proposal.

---

## Why Flash “has a place in the sun”

Flash deliberately **combines the best parts** of today’s popular stacks:

* **Gin’s reliability and `net/http` compatibility** (interop, context, HTTP/2 semantics).
* **Fiber’s ergonomic developer experience** (clean routing, expressive middleware patterns).
* **Flash’s twist**: **a minimal core** with **well‑defined boundaries** and a **first‑class middlewares ecosystem**. This ensures small, predictable APIs in core while still letting teams opt into powerful features when they need them.
