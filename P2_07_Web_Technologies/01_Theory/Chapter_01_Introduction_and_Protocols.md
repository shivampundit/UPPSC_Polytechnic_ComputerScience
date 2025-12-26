# Chapter 01: Introduction and Protocols

## Objectives
- Explain client–server and the HTTP lifecycle from DNS to render.
- Compare HTTP/1.1, HTTP/2, and HTTP/3; discuss TLS 1.3 handshake.
- Apply caching, compression, content negotiation, and security headers.

## Theory

### Web Architecture Overview
- Flow: Browser → DNS resolve → TCP/TLS connect → HTTP request → HTTP response → render HTML/CSS/JS → subresource fetches (CSS/JS/images/fonts) → paint/composite.
- Tiers: Browser, CDN/Edge, Web server (Nginx/Apache), App server (Node/Spring/Django), Database/Cache (SQL/NoSQL, Redis), Object storage (images/videos).
- Rendering paths: SSR (HTML from server), CSR (JS bundles render), Hybrid (ISR/SSG), SPA vs MPA.

### Core Protocols

#### DNS (Domain Name System)
- Resolution flow: Recursive resolver → root servers → TLD servers → authoritative nameservers.
- Query types: A (IPv4), AAAA (IPv6), CNAME (alias), NS (nameserver), MX (mail), TXT (arbitrary text), SRV (service location).
- TTL (Time To Live): Controls caching duration in seconds; balance between propagation speed and load.
- DNSSEC: Chain of trust using RRSIG (signatures), DNSKEY, DS records; prevents cache poisoning.
- Performance: Typical resolution ~20-120ms; use DNS prefetch (`<link rel="dns-prefetch">`).

#### TCP/IP Stack
- TCP features: 3-way handshake (SYN, SYN-ACK, ACK), sequence numbers, flow control (window size), congestion control (slow start, congestion avoidance, fast retransmit/recovery).
- Congestion algorithms: Reno, Cubic (Linux default), BBR (bandwidth-delay product); tune via `tcp_congestion_control`.
- Ports: 1-1023 privileged; ephemeral ports 32768-60999 (Linux); HTTP=80, HTTPS=443.
- RTT impact: Each round-trip adds latency; TLS 1.3 aims for 1-RTT or 0-RTT resumption.

#### HTTP Semantics (RFC 9110/9111)
- Methods: GET (safe, idempotent), HEAD (metadata only), POST (not idempotent), PUT (replace, idempotent), PATCH (partial update), DELETE (idempotent).
- Status codes: 200 OK, 201 Created, 204 No Content, 301 Moved Permanently, 302 Found, 304 Not Modified, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 429 Too Many Requests, 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout.
- Header categories: General (Cache-Control, Connection), Request (Accept, User-Agent, If-None-Match), Response (ETag, Location, Set-Cookie), Representation (Content-Type, Content-Length, Content-Encoding).

#### HTTPS/TLS 1.3
- TLS 1.3 handshake (1-RTT):
  1. ClientHello: supported versions, cipher suites, key_share (ECDHE public key), signature_algorithms, supported_groups.
  2. ServerHello: chosen cipher, key_share, EncryptedExtensions, Certificate, CertificateVerify, Finished.
  3. Client Finished → encrypted application data.
- 0-RTT resumption: PSK (pre-shared key) from previous session; risk of replay attacks (use cautiously).
- Cipher suites: TLS_AES_128_GCM_SHA256, TLS_AES_256_GCM_SHA384, TLS_CHACHA20_POLY1305_SHA256 (mandatory in TLS 1.3).
- Forward secrecy: ECDHE ensures past sessions can't be decrypted even if private key compromised.
- Certificate chain validation: Root CA (trusted anchor) → Intermediate CA(s) → Leaf (server cert); check expiry, revocation (OCSP/CRL), subject alternative names (SAN).

### URL Anatomy
- Scheme (http/https), host, port, path, query, fragment; origin = scheme + host + port.
- Example: https://example.com:443/products?id=5#reviews.

### HTTP Versions and Performance

#### HTTP/1.1 (RFC 7230-7235)
- Persistent connections (Connection: keep-alive); reuse TCP to amortize handshake cost.
- Pipelining: send multiple requests without waiting for responses; rarely used due to head-of-line blocking.
- Limitations: TCP HOL blocking (lost packet stalls all streams), multiple parallel connections (6-8 per host) increase overhead.
- Typical page load: 10-50 resources; each requires request/response cycle.

#### HTTP/2 (RFC 7540)
- Binary framing layer: streams (logical request/response), frames (smallest unit), messages (complete request/response).
- Frame types: DATA, HEADERS, PRIORITY, RST_STREAM, SETTINGS, PUSH_PROMISE, PING, GOAWAY, WINDOW_UPDATE, CONTINUATION.
- Multiplexing: interleave multiple streams over single TCP connection; stream ID identifies each.
- Header compression (HPACK): static/dynamic tables; Huffman encoding; reduces overhead from ~800B to ~50B per request.
- Server push: proactively send resources; deprecated due to complexity and cache issues; prefer preload hints.
- Flow control: per-stream and connection-level WINDOW_UPDATE frames prevent buffer overflow.
- Performance gains: Typically 20-50% faster page loads; eliminates need for domain sharding, sprite sheets.

#### HTTP/3 (RFC 9114)
- Transport: QUIC (RFC 9000) over UDP; combines transport + TLS; no TCP HOL blocking at packet level.
- Streams: independent; packet loss affects only one stream.
- Connection migration: survives IP/port changes (mobile networks); uses connection ID.
- 0-RTT connection setup: combine TLS and QUIC handshakes.
- QPACK header compression: modified HPACK to tolerate out-of-order delivery.
- Adoption: ~30% of top sites (2025); requires UDP not blocked by middleboxes.
- Performance: 10-30% latency reduction in lossy networks; faster mobile performance.

#### Compression
- Content-Encoding: gzip (deflate, ~60-70% reduction), brotli (br, ~15-20% better than gzip; levels 1-11), zstd (emerging).
- Trade-offs: Higher compression = more CPU; brotli level 4-5 balances speed/size.
- Transfer-Encoding: chunked (streaming responses without known length).

### Caching and Content Negotiation

#### Cache-Control Directives
- Response: `max-age=3600` (fresh for 1hr), `s-maxage=7200` (shared cache override), `public` (cacheable by any), `private` (user-specific), `no-store` (never cache), `no-cache` (revalidate before use), `must-revalidate` (don't serve stale).
- Request: `max-age=0` (force revalidation), `no-cache`, `only-if-cached`.
- Immutable: `Cache-Control: public, max-age=31536000, immutable` for content-addressed assets (hashed filenames).

#### Validators and Conditional Requests
- ETag: opaque identifier (strong: `"abc123"`, weak: `W/"abc123"`); typically hash or version.
- Last-Modified: timestamp; second-level granularity.
- Conditional requests: `If-None-Match: "abc123"` or `If-Modified-Since: Wed, 21 Oct 2024 07:28:00 GMT`.
- Response: 304 Not Modified (empty body) if unchanged; includes updated cache headers.
- Savings: 95%+ bandwidth for unchanged resources.

#### Vary and Cache Keys
- Vary header: `Vary: Accept-Encoding, Accept-Language` signals cache must key by these headers.
- Over-vary problem: too many dimensions fragment cache; balance specificity vs hit rate.
- Compression: `Vary: Accept-Encoding` mandatory when serving gzip/br.

#### Content Negotiation
- Proactive: client sends `Accept: text/html, application/xhtml+xml; q=0.9, */*; q=0.8`; q=quality factor.
- Server selects representation; responds with `Content-Type: text/html; charset=UTF-8`.
- Language: `Accept-Language: en-US, en; q=0.9, fr; q=0.5` → `Content-Language: en-US`.
- Encoding: `Accept-Encoding: gzip, br` → `Content-Encoding: br`.

### Security Headers and Best Practices

#### Key Security Headers
- **Strict-Transport-Security (HSTS)**: `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`
  - Forces HTTPS; prevents SSL stripping attacks; preload list built into browsers.
- **Content-Security-Policy (CSP)**: `Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-abc123'; style-src 'self' 'unsafe-inline'`
  - Mitigates XSS by restricting resource origins; use nonces/hashes for inline scripts.
  - Directives: default-src, script-src, style-src, img-src, connect-src, font-src, frame-ancestors, form-action.
  - Report-only mode: `Content-Security-Policy-Report-Only` for testing.
- **X-Content-Type-Options**: `X-Content-Type-Options: nosniff`
  - Prevents MIME-type sniffing; stops executing `text/plain` as JS.
- **X-Frame-Options**: `X-Frame-Options: DENY` or `SAMEORIGIN`
  - Prevents clickjacking; superseded by CSP `frame-ancestors` but widely supported.
- **Referrer-Policy**: `Referrer-Policy: strict-origin-when-cross-origin`
  - Controls `Referer` header; options: no-referrer, origin, strict-origin.
- **Permissions-Policy** (formerly Feature-Policy): `Permissions-Policy: geolocation=(), camera=()`
  - Restricts browser features.

#### Cookie Security
- Attributes: `Set-Cookie: sessionid=abc; Secure; HttpOnly; SameSite=Strict; Path=/; Max-Age=3600`
  - **Secure**: HTTPS only; prevents MITM on cookie.
  - **HttpOnly**: No JS access; mitigates XSS cookie theft.
  - **SameSite**: `Strict` (no cross-site), `Lax` (safe methods OK), `None` (requires Secure).
- Cookie prefixes: `__Secure-` (must have Secure), `__Host-` (Secure + no Domain + Path=/).

#### CORS (Cross-Origin Resource Sharing)
- Simple requests: GET/HEAD/POST with standard headers; no preflight.
- Preflight: OPTIONS request for non-simple methods/headers.
- Response headers: `Access-Control-Allow-Origin: https://example.com`, `Access-Control-Allow-Methods: GET, POST`, `Access-Control-Allow-Headers: Content-Type, Authorization`, `Access-Control-Max-Age: 86400` (cache preflight).
- Credentials: `Access-Control-Allow-Credentials: true` + `withCredentials: true` in fetch; cannot use wildcard origin.

#### Common Attacks and Mitigations
- **XSS (Cross-Site Scripting)**: Inject malicious scripts. *Mitigation*: CSP, escape outputs, HttpOnly cookies.
- **CSRF (Cross-Site Request Forgery)**: Force authenticated user to perform actions. *Mitigation*: Anti-CSRF tokens, SameSite cookies, check Origin/Referer.
- **Clickjacking**: Overlay transparent iframe. *Mitigation*: X-Frame-Options, CSP frame-ancestors.
- **SSL Stripping**: Downgrade HTTPS to HTTP. *Mitigation*: HSTS + preload list.
- **Man-in-the-Middle**: Intercept traffic. *Mitigation*: TLS with certificate validation.

### Development Strategies and Tooling
- Progressive enhancement, responsive design (media queries), accessibility (WCAG), performance budgets.
- Tooling: Package managers (npm/maven), bundlers (Vite/Webpack), linters/tests, CI/CD; observability (logs/metrics/traces).

## Key Terms
- DNS/DNSSEC, HTTP/1.1, HTTP/2, HTTP/3/QUIC, TLS 1.3, URL/origin, Cache-Control, ETag, CSP, CORS.

## Quick Revision
- HTTP is stateless; TLS adds confidentiality/integrity/authenticity.
- HTTP/2 multiplexing; HTTP/3 over QUIC removes TCP HOL blocking.
- Cache-Control + ETag enable revalidation (304); use gzip/br.

## Exam Tips
- Draw URL→DNS→TLS→HTTP→Render with timing; annotate headers.
- Compare HTTP versions with one-liners on benefits/limitations.
- List top security headers and what each mitigates.

## Practice Questions
1. Trace a full URL→render flow with timing estimates: DNS (50ms), TCP handshake (100ms), TLS 1.3 (100ms), HTTP request/response (150ms), render (200ms). Identify optimization opportunities.
2. Compare HTTP/1.1 vs HTTP/2 vs HTTP/3 for loading 100 small resources (10KB each) under 1% packet loss. Calculate theoretical improvements.
3. Design Cache-Control + ETag strategy for: (a) API responses that change hourly, (b) versioned static assets, (c) user-specific data.
4. Given CSP `default-src 'self'; script-src 'nonce-xyz'`, explain what's blocked and how inline scripts are allowed.
5. Implement CORS preflight handling: server must allow `POST` with `Authorization` header from `https://app.example.com`; write request/response headers.
6. Explain TLS 1.3 handshake steps and cipher suite negotiation; contrast with 0-RTT resumption and its replay attack risks.
