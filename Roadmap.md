# GoFlash Roadmap

This document outlines the long-term product and engineering roadmap for GoFlash.

---

## 0) Executive summary

GoFlash aims to combine Fiber-like ergonomics and speed with the compatibility and reliability of net/http. The core is intentionally small and explicit; middleware provides production features; examples demonstrate patterns. Our north star is a minimal, composable, standard-library-first framework with high performance and great DX.

Key themes for the next milestones:

- **P0**: Core hardening (security headers, real client IP, request size limits, conditional responses), API stabilizations, docs/examples completeness, and interop polish
- **P1**: Developer experience upgrades (form/query binding, testing helpers, content negotiation), security and caching helpers
- **P2**: Ecosystem integrations maintained outside the core (auth/JWT/OAuth2, Prometheus, GraphQL, gRPC-gateway, swagger/openapi, advanced stores)

---

## 1) Framework backlog by priority

Legend: P0 (must-have for 1.0), P1 (high-value next), P2 (nice-to-have). “Core” means in <https://github.com/goflash/flash> repo; “External” means separate module/repo under goflash org where appropriate.

### P0 – Must-have for a stable 2.0

- Real IP and Trusted Proxies (Core)
  - Add RealIP middleware that derives client IP from X-Forwarded-For/X-Real-IP based on trusted proxies list.
  - Rationale: correct rate limiting, logging, and auditing in proxied environments.
  - Scope: small, net/http-only, zero heavy deps.

- Security Headers (Core)
  - Middleware to set common security headers: Strict-Transport-Security, X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Permissions-Policy, Content-Security-Policy (configurable), Cross-Origin-* headers where applicable.
  - Rationale: security hardening defaults; lightweight implementation.

- Request Size Limit / Body Limit (Core)
  - Middleware to cap max request body size (per route or global). Integrate with BindJSON path.
  - Rationale: protect resources; easy to configure.

- Conditional Requests & ETag helpers (Core)
  - Utilities/middleware to set ETag/Last-Modified and honor If-None-Match/If-Modified-Since.
  - Rationale: bandwidth and cache friendliness; simple helper around standard headers.

- Cache-Control utilities (Core)
  - Small helper to set sane Cache-Control/Expires/Vary headers; optional middleware for common patterns (immutable assets, private, no-store).

- Examples completeness pass (Core + External)
  - Fill gaps across routing, platform, I/O, middleware, validation, testing.

- API stabilization and docs (Core)
  - Freeze public surface (App, Ctx, middleware contracts); add godocs and upgrade notes; document performance characteristics and guarantees.

- Interop polish (Core)
  - Ensure Mount/HandleHTTP edge cases (prefix stripping, double slashes, methodNA/OPTIONS) are fully covered in docs/examples.

### P1 – High-value next

- Form and Query Binding (Core, minimal deps)
  - Add BindForm (application/x-www-form-urlencoded, multipart/form-data) and BindQuery helpers.
  - Use standard library where possible; avoid heavy reflection frameworks; keep strict/weak decoding modes consistent with JSON binders.

- Content Negotiation helpers (Core)
  - Lightweight helper to negotiate content type (Accept header) and respond with chosen renderer (JSON/string/raw); keep renderers opt-in.

- BasicAuth middleware (Core)
  - Extremely small, optional; useful for admin endpoints and local tools.

- Real-time streaming helpers (External)
  - Server-Sent Events minimal helper; patterns for chunked streaming and long polling (examples + tiny package if needed).

- Router enhancements (Core)
  - Optional parameters ergonomics where safe; 404/405 configuration ergonomics; canonical redirect toggles documented.

- Testing helpers (External)
  - Small testkit around net/http/httptest simplifying handler invocation with Ctx assertions.

### P2 – Nice-to-have / ecosystem

- Brotli compression (External)
  - Optional middleware using andybalholm/brotli; auto-negotiate between gzip/br.

- Advanced auth (External)
  - JWT (sign/verify), OAuth2 resource server helpers; kept outside core due to deps and policy surface.

- Metrics and profiling (External)
  - Prometheus (promhttp) integration patterns, pprof mounting convenience.

- API tooling (External)
  - OpenAPI/Swagger annotations/export, GraphQL (gqlgen) mounting, grpc-gateway interop examples.

- Session stores (External)
  - Redis and SQL stores implementing the session Store interface.

---

## 2) Middleware candidates for Core vs External

Guideline:

- Core middleware must be lightweight, net/http-only, and depend only on standard library or tiny utility packages.
- Middleware requiring heavy external deps, complex configuration, or domain-specific policies should live outside the core.

- Core candidates (additions)
  - RealIP / TrustedProxies: trust configuration + IP extraction
  - SecurityHeaders: HSTS, X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Permissions-Policy, optional CSP
  - BodyLimit / RequestSizeLimit
  - Conditional Requests (ETag/Last-Modified) + If-None-Match/If-Modified-Since handling
  - BasicAuth (tiny)

- Already in core (present today)
  - Logger, Recover, CORS, Timeout, OpenTelemetry, Sessions (in-memory), Gzip, Request ID, Rate Limit, Buffer, CSRF, Validator I18n

- External by design
  - Brotli compression (andybalholm/brotli)
  - JWT/OAuth2 auth, signed cookies, password hashing
  - Prometheus metrics, pprof convenience
  - Tracing backends beyond OTel defaults (vendor-specific presets)
  - Redis/SQL session stores
  - WebSocket helpers beyond standard library (gorilla/websocket, nhooyr/websocket)

---

## 3) Third-party net/http-compatible middleware landscape

Indicative options to integrate when core omits functionality. Order reflects rough ecosystem adoption and stability as of 2025; verify star counts and maintenance status before recommending in docs.

- CORS
  - rs/cors – well-known, net/http compatible, simple API, stable

- CSRF
  - gorilla/csrf – mature API; note: Gorilla org archives/maintenance status should be checked; alternative below
  - justinas/nosurf – lightweight, pure net/http, actively used

- Compression
  - nytimes/gziphandler – popular gzip handler for net/http
  - andybalholm/brotli – for Brotli support (with custom handler)

- Rate limiting / throttling
  - didip/tollbooth – widely used simple rate limiter (net/http)
  - go-chi/httprate – lightweight middleware based on x/time/rate
  - throttled/throttled – older, token-bucket algorithms with stores

- Request ID
  - go-chi/middleware RequestID – simple UUID-based request ID

- Real IP
  - tomasen/realip – extract client IP from headers
  - go-chi/middleware RealIP – similar functionality

- Security headers
  - unrolled/secure – battle-tested secure headers for net/http

- Logging
  - rs/zerolog/hlog – efficient logging helpers for net/http
  - go-chi/middleware Logger – simple logger
  - gorilla/handlers – common logging and CORS helpers (check maintenance status)

- Observability
  - go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp – de facto OTel server instrumentation for net/http

- Metrics
  - github.com/prometheus/client_golang/prometheus/promhttp – Prometheus HTTP metrics handler

- WebSockets
  - gorilla/websocket – very popular; stable; widely used
  - nhooyr.io/websocket – modern alternative; context-aware

Recommendation matrix (high-level):

- Prefer small, widely-used libs with active maintenance and net/http-first APIs.
- When a core feature overlaps (e.g., gzip, requestid), use GoFlash middleware; otherwise, recommend a third-party with a tiny adapter example in goflash/examples.

---

## 4) Examples roadmap (what’s missing)

Reference: [goflash/examples](https://github.com/goflash/examples) currently includes categories for Routing, Middleware, Platform, I/O, Validation. Below is a proposed backlog of missing examples to expand breadth and depth. Items marked [core] showcase built-in features; [external] demonstrate third-party interop.

### Routing

- Redirects and canonical URLs [core]
- Trailing slash behavior and 404/405 customization [core]
- Custom methods and preflight OPTIONS handling [core]
- Path params: typed parsing (int/uint64/bool/float/UUID) with defaults and error branches [core]
- Route-level middleware error handling patterns [core]
- Mounting sub-apps and multiple ServeMux trees [core]
- JSON and streaming response patterns per route [core]

### Middleware (security and performance)

- Security headers (HSTS, CSP, etc.) [core]
- Body size limit and graceful error response [core]
- RealIP & Trusted proxies configuration [core]
- Conditional requests: ETag/If-None-Match and Last-Modified/If-Modified-Since [core]
- BasicAuth for admin endpoints [core]
- Brotli + gzip content negotiation [external]
- JWT auth (token verification + claims) [external]
- Prometheus metrics (promhttp) endpoint [external]
- pprof mounting under /debug/pprof [external]

### Platform

- TLS + HTTP/2 server setup (production-ready timeouts) [core]
- HTTP/3 (quic-go http3) quickstart [external]
- Graceful shutdown with in-flight work and timeouts [core]
- Zero-downtime restart patterns (systemd, container) [external]
- Config via env/flags with structured logging (slog) [core]
- Structured logging field correlation with request ID [core]
- OpenTelemetry with OTLP exporter (local collector) [external]

### I/O

- Multipart form upload with size limits and streaming save [core]
- Large file streaming with io.Copy and proper headers [core]
- Range requests and resumable downloads [core]
- Server-Sent Events (SSE) – ticker and cancellation [external]
- WebSocket broadcast/chat room with graceful closure [external]
- Templates: layouts, partials, and caching [external]

### Validation & Binding

- BindForm (urlencoded + multipart) and validation errors mapping [core]
- BindQuery with typed defaults and error handling [core]
- Custom validators (e.g., UUID, enum) [external]
- Sanitization patterns (normalization, trimming) [external]

### Testing & Benchmarks

- Unit testing route handlers with httptest and Ctx assertions [core]
- Middleware testing: ordering, error propagation, short-circuiting [core]
- Benchmark harness for typical endpoints (ping, params, JSON) [external]

---

## 5) Current state snapshot (for context)

### Implemented in core today

- Routing: groups, nested groups, ANY, Handle, Mount/HandleHTTP, static files (single and multi-dir), 404/405 hooks
- Context helpers: typed Param*/Query*, JSON/String/Send, BindJSON (strict/weak), Set/Get values, status/header helpers, pooled buffers
- Hooks: OnError, NotFound, MethodNA
- Logging: slog support and logger-in-context helpers

### Built-in middleware present

- Logger, Recover, CORS, Timeout, OpenTelemetry, Sessions (in-memory), Gzip, Request ID, Rate Limit, Buffer, CSRF, Validator I18n

### Examples present (external repo, non-exhaustive)

- Routing: basic, any_methods, grouping, group_nested, headers_status, http_mount, method_not_allowed, nethttp_compat, query_params
- Middleware: cors_timeout, csrf, gzip_requestid_ratelimit, logger_from_context, middleware, sessions
- Platform: context, context_cancel, custom_logger_zap, error_handling, graceful_shutdown, onerror_notfound, otel
- I/O: cookies, static, templates, websocket
- Validation: binding_json, validation, validation_with_i18n

---

## 6) Acceptance criteria and success metrics

- v2.0 readiness (P0):
  - Core: RealIP/TrustedProxies, SecurityHeaders, BodyLimit, Conditional Requests/ETag, Cache helpers
  - Docs: API docs for all core types and middleware; interop docs; security and performance guides
  - Examples: at least 70% of “P0/P1 core examples” published in examples repo
  - Stability: green CI, coverage maintained; zero breaking changes without migration notes

- Ecosystem:
  - External modules: at least 3 integrations (e.g., Prometheus, Brotli, JWT) showcased with runnable examples
  - Community feedback incorporated via issues/PRs; publish roadmap and triage cadence

---

## 7) Risks and mitigations

- Scope creep in core: adhere to “standard library first, lightweight only” rule; put heavy features in external modules
- Maintenance load: prefer tiny deps; leverage widely-used libs for external integrations
- Security regressions: add security guidance and tests (headers, CSRF, limits)
- Performance regressions: keep microbenchmarks for JSON, gzip, buffer, routing; track allocations per request
