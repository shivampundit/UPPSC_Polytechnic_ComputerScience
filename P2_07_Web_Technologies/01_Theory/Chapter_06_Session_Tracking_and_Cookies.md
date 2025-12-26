# Chapter 06: Session Tracking and Cookies

## Objectives
- Handle HTTP methods and manage state across stateless HTTP.
- Use cookies, URL rewriting, hidden fields, server sessions, and JWTs.
- Implement redirects/forwards, CSRF protection, and secure cookie/session practices.

## Theory

### HTTP Methods
- GET: retrieve; cacheable, idempotent; query parameters.
- POST: create/process; not idempotent; body payload; use PRG to avoid resubmits.
- PUT/PATCH/DELETE: update/partial update/delete; consider idempotency and safety semantics.

### Redirect vs Forward
- Redirect (3xx): client issues new request; URL changes; no request attributes; good after POST (PRG), external links.
- Forward: server internal dispatch; URL unchanged; request attributes preserved; used for rendering JSP after validation.

### Session Tracking Techniques

#### Cookies
- **Anatomy**: `Set-Cookie: name=value; Domain=.example.com; Path=/; Max-Age=3600; Secure; HttpOnly; SameSite=Lax`.
- **Domain**: `.example.com` includes subdomains; omit for exact host only; cannot set for other domains (security).
- **Path**: `/admin` limits cookie to /admin/*; default `/`.
- **Max-Age/Expires**: Max-Age in seconds; Expires as date; omit for session cookie (cleared on browser close).
- **Secure**: HTTPS only; prevents plaintext transmission.
- **HttpOnly**: No `document.cookie` access; mitigates XSS cookie theft.
- **SameSite**:
  - `Strict`: Never sent cross-site; login won't work from external link.
  - `Lax`: Sent on top-level navigation (GET); not on <img>, <iframe>; default in modern browsers.
  - `None`: Sent cross-site; requires `Secure`.
- **Cookie prefixes**: `__Secure-token` (must have Secure), `__Host-token` (Secure + Path=/ + no Domain).

#### URL Rewriting
- **Mechanism**: Append `;jsessionid=ABC123` to URLs when cookies disabled.
- **Risks**: Session ID in logs, referrer headers, browser history; prefer cookies.

#### Hidden Fields
- **Technique**: `<input type="hidden" name="sessionToken" value="xyz"/>`; submitted with form.
- **Limitations**: Only works for forms; easily tampered; not for general state.

#### Server Sessions
- **Storage**: In-memory (Tomcat default, not distributed), database (JDBC), cache (Redis, Memcached).
- **Session ID**: Random, unpredictable; typically 128-bit; sent as cookie (`JSESSIONID`).
- **Eviction**: Timeout (30 min default); explicit invalidation (`session.invalidate()`).

#### JWTs (JSON Web Tokens)
- **Structure**: `header.payload.signature` (Base64URL-encoded).
  - Header: `{"alg":"HS256","typ":"JWT"}`.
  - Payload: `{"sub":"user123","role":"admin","exp":1735257600}`.
  - Signature: HMAC-SHA256(header + payload, secret) or RSA signature.
- **Verification**: Check signature, expiry (`exp`), issuer (`iss`), audience (`aud`).
- **Advantages**: Stateless, scalable, cross-domain.
- **Disadvantages**: Cannot revoke easily (use short TTL + refresh tokens); size (few KB in header).
- **Storage**: `Authorization: Bearer <token>` header; avoid localStorage (XSS risk); prefer `httpOnly` cookie with anti-CSRF.

### Secure Sessions

#### Cookie Security Best Practices
- **Attributes**: Always set `Secure` (HTTPS), `HttpOnly` (block JS), `SameSite=Lax or Strict` (CSRF mitigation).
- **Expiry**: Short-lived for sensitive cookies (e.g., 15 min); refresh token pattern for long sessions.

#### Session Fixation Defense
- **Attack**: Attacker sets victim's session ID (e.g., via URL); victim logs in; attacker uses same ID.
- **Mitigation**: Regenerate session ID on authentication state change:
```java
HttpSession oldSession = request.getSession(false);
if (oldSession != null) oldSession.invalidate();
HttpSession newSession = request.getSession(true); // new ID
newSession.setAttribute("user", authenticatedUser);
```

#### CSRF (Cross-Site Request Forgery)
- **Attack**: Malicious site triggers authenticated request to victim site (e.g., `<img src="https://bank.com/transfer?to=attacker&amount=1000">`).
- **Mitigation**:
  1. **Anti-CSRF token**: Generate random token, store in session, include in forms/AJAX headers; verify on server.
     ```java
     String token = UUID.randomUUID().toString();
     session.setAttribute("csrfToken", token);
     // In JSP: <input type="hidden" name="csrfToken" value="${csrfToken}"/>
     // On POST: verify request.getParameter("csrfToken").equals(session.getAttribute("csrfToken"))
     ```
  2. **SameSite cookies**: `SameSite=Lax` prevents cookie on cross-site POST.
  3. **Origin/Referer check**: Verify `Origin` or `Referer` header matches expected domain.

#### Session Hijacking Prevention
- **Bind to IP/User-Agent**: Risky (mobile IP changes, UA spoofing); use cautiously.
- **Short timeouts**: Auto-logout after inactivity.
- **Detect anomalies**: Sudden location change, multiple concurrent sessions.

### Handling Requests (Servlets)
- `doGet` for retrieval (idempotent), `doPost` for mutations; set `request.setCharacterEncoding("UTF-8")` early.
- Parameters: `request.getParameter`, multipart handling for uploads; set attributes and forward/redirect.
- Filters for auth: check session/JWT; attach user principal to request context.

### Caching and Idempotency
- Mark unsafe responses with `Cache-Control: no-store`; set `ETag`/`Last-Modified` for GET.
- Idempotency keys for POST to avoid duplicates; retry-safe APIs.

## Key Terms
- Cookie attributes, Session ID, JWT, CSRF, Redirect, Forward, URL rewriting, PRG, Idempotency key.

## Quick Revision
- Redirect = new request; Forward = server handoff.
- Secure cookies: HttpOnly, Secure, SameSite; rotate session IDs on login.
- CSRF tokens for state-changing requests from browsers.

## Exam Tips
- Diagram login with session creation, CSRF token issuance, and PRG.
- List cookie attributes and map to threats (XSS/CSRF/transport).

## Practice Questions
1. Implement session-based auth: servlet checks credentials, regenerates session ID, sets user attribute; filter validates session on protected routes; logout invalidates session.
2. Create JWT: payload `{"sub":"user123","role":"admin","exp":<1h from now>}`; sign with HMAC-SHA256; send in `Authorization: Bearer` header; write server code to validate signature and expiry.
3. Compare server sessions vs JWT for: (a) mobile app with 1M users, (b) multi-region deployment, (c) need for instant revocation; recommend approach for each.
4. Implement CSRF protection: generate token on form load, store in session, include in hidden field; validate on POST; reject if mismatch.
5. Analyze cookie: `Set-Cookie: token=abc; Domain=.example.com; Path=/api; Max-Age=3600; Secure; HttpOnly; SameSite=Strict` — explain each attribute and security implications.
6. Implement idempotency for `POST /orders`: client sends `Idempotency-Key: <UUID>` header; server stores key+response in cache for 24h; subsequent requests with same key return cached response.
