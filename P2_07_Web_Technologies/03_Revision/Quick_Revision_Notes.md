# Quick Revision Notes

## Ch 01: Intro & Protocols
- HTTP lifecycle: DNS (20-120ms) → TCP/QUIC (1-2 RTT) + TLS 1.3 (1-RTT) → HTTP → render.
- HTTP/1.1 vs HTTP/2 vs HTTP/3: HOL (TCP vs none), multiplexing (no vs yes), transport (TCP vs QUIC).
- TLS 1.3: ClientHello → ServerHello + cert + Finished; ECDHE for PFS; AEAD ciphers (AES-GCM/ChaCha20-Poly1305).
- Caching: `Cache-Control` (max-age/s-maxage/public/private/no-store), validators (`ETag`/`If-None-Match`, `Last-Modified`/`If-Modified-Since`), `Vary`, 304.
- Negotiation: `Accept*` ↔ `Content-*`; compression: gzip (~60-70%), brotli (~15-20% better, levels 1-11).
- Security headers: HSTS (preload list), CSP (nonces/hashes, report-only), XFO/XCTO, Referrer-Policy, Permissions-Policy; CORS preflight for non-simple requests.
- Attacks: XSS (CSP + escape), CSRF (tokens + SameSite), clickjacking (XFO/CSP frame-ancestors), SSL stripping (HSTS).

## Ch 02: Dev & Projects
- Architecture: layered/clean/hexagonal; API-first with OpenAPI; error model (problem+json); twelve-factor app.
- REST: resource URIs, methods, pagination (cursor vs offset), filtering/sorting, versioning (header/path), idempotency keys, rate limiting (X-RateLimit-*).
- gRPC: protobuf, HTTP/2, streaming, 7-10x smaller payloads; vs REST (typed vs flexible).
- GraphQL: single endpoint, flexible queries, N+1 problem (DataLoader), caching (persisted queries).
- WebSocket: full-duplex, frame types, auth in upgrade; SSE: unidirectional, event-stream, auto-reconnect.
- CDN: edge caching (90%+ hit ratio), TTFB reduction (50-200ms), image optimization, TLS termination, cache keys (URL + Vary).
- Observability: RED (Rate/Errors/Duration) or USE (Utilization/Saturation/Errors); SLI/SLO/SLA; tracing (OpenTelemetry); p95/p99 latency.
- CI/CD: blue/green (atomic switch), canary (5%→50%→100%, abort on error spike), rolling (gradual).

## Ch 03: Java & Scripting
- Java: thread-per-request (Tomcat default 200); avoid instance vars (use `AtomicInteger`/local); connection pooling (HikariCP); JPA transactions (ACID, isolation levels); bcrypt/argon2 for passwords.
- Spring: `@RestController`, `@GetMapping`, `@RequestBody`, `@ExceptionHandler`, DI with `@Autowired`.
- JS: closures (retain outer vars); prototypes (inheritance chain); arrow functions (lexical `this`).
- Modules: ESM `import/export`; dynamic imports for code-splitting; bundlers (Vite/Webpack).
- DOM: `querySelector`, delegation (attach to parent, check `event.target`), `addEventListener({once, passive})`.
- Async: callbacks → promises → async/await; combinators (`all`, `race`, `any`, `allSettled`).
- Event loop: call stack → microtasks (promises) → one macrotask (setTimeout) → microtasks → render.
- Fetch/CORS: simple vs preflight (OPTIONS); credentials (`{credentials: 'include'}` + `Access-Control-Allow-Credentials`).

## Ch 04: XML & DHTML
- Parsers: DOM (tree, random access, high memory), SAX (event stream: startElement/endElement, low memory, stateful), StAX (pull, app-controlled iteration).
- Validation: DTD (weak types, no namespaces), XSD (types, facets, inheritance), RELAX NG (compact syntax).
- XPath: axes (child/parent/descendant), predicates (`[price>20]`), functions (count/sum/concat).
- XSLT: template-based transforms; match patterns, apply-templates, value-of.
- DHTML: DOM + CSS transitions/animations; `documentFragment` for batch; `requestAnimationFrame` for 60fps; debounce/throttle.

## Ch 05: Servlets & JSP
- Lifecycle: init() once → service() per request (multi-threaded) → destroy() on shutdown; filters wrap; listeners observe.
- Thread safety: avoid instance vars; use local vars/`ThreadLocal`/`AtomicInteger`.
- Dispatcher: forward (server-side, URL unchanged, attrs preserved) vs redirect (client 302, new request); PRG after POST.
- Filters: `doFilter(req, resp, chain)`; chain.doFilter passes to next; auth/logging/CORS cross-cutting.
- Listeners: `ServletContextListener` (app init/destroy), `HttpSessionListener` (session create/destroy).
- JSP: compiles to servlet; implicit objects (request/response/session/application/out); EL `${user.name}` accesses scoped vars.
- JSTL: `<c:forEach>`, `<c:if>`, `<c:out escapeXml="true">`; avoid scriptlets; use tags/EL; fmt for i18n.

## Ch 06: Sessions & Cookies
- Cookies: `Secure` (HTTPS), `HttpOnly` (no JS), `SameSite` (Lax/Strict/None); `Domain`/`Path` scope; `Max-Age`/`Expires` lifetime; prefixes (`__Secure-`, `__Host-`).
- Session tracking: cookies (most common), URL rewriting (session ID in URL, risky), hidden fields (forms only), server sessions (in-memory/DB/cache).
- JWTs: `header.payload.signature` (Base64URL); verify signature + expiry; stateless; hard to revoke (use short TTL + refresh token); store in `Authorization: Bearer` or httpOnly cookie.
- Session fixation: attacker sets victim ID; victim logs in; attacker uses ID. *Fix*: regenerate session ID on login (`session.invalidate()` → new session).
- CSRF: malicious site triggers authenticated action. *Mitigations*: anti-CSRF token (random, session-stored, verified on POST), `SameSite=Lax/Strict`, Origin/Referer check.
- Idempotency: `Idempotency-Key` header for POST; server caches key+response for 24h; duplicate requests return cached response.

## Pitfalls
- Caching authenticated responses with `public`; mixing http/https; missing `charset=UTF-8`.
- Blocking UI thread with heavy JS; not cleaning event listeners (leaks); N+1 in GraphQL resolvers.
- Storing PII in JWT; not rotating session IDs on privilege change; weak CSP allowing `unsafe-inline`.
- Servlet instance vars causing races; not closing DB connections; missing `@Transactional` rollback.
- CORS wildcard `*` with credentials (invalid); over-vary fragmenting cache.

## Mini-Checklist
- Performance: compress + cache + HTTP/2/3 + preconnect/preload.
- Security: TLS, headers, CSRF, input validation, secrets mgmt.
- Reliability: idempotency, timeouts/retries, circuit breakers.
