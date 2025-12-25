# Chapter 06: Session Tracking and Cookies

## Objectives
- Handle HTTP methods and manage sessions across stateless requests.
- Use cookies, URL rewriting, hidden fields, and server sessions.
- Implement redirects/forwards and secure session practices.

## Theory

### HTTP Methods
- GET: Retrieve resources; cacheable, idempotent; parameters in query string.
- POST: Submit data; changes server state; body payload.
- Others: PUT, DELETE, PATCH; use appropriately in REST APIs.

### Redirect vs Forward
- Redirect: Client receives 3xx response and issues new request; changes URL; loses request attributes.
- Forward: Server-side handoff to another resource; URL unchanged; preserves request scope.

### Session Tracking Techniques
- Cookies: Small key–value data stored by browser; `Set-Cookie`/`Cookie` headers; attributes (Path, Domain, Max-Age, Secure, HttpOnly, SameSite).
- URL Rewriting: Append session IDs to URLs when cookies are disabled.
- Hidden Fields: Carry session data in forms; limited to form flows.
- Server Sessions: Maintain state in server memory/store mapped to session ID.

### Secure Sessions
- Use `HttpOnly` (blocks JS access), `Secure` (HTTPS only), `SameSite` (protects against CSRF).
- Regenerate session IDs upon login; set sensible expiry; store minimal PII.

### Handling Requests (Servlets)
- `doGet` for safe retrieval; `doPost` for form submissions.
- Access parameters via `request.getParameter("name")`; set attributes and forward/redirect accordingly.

## Key Terms
- Cookie attributes, Session ID, CSRF, Redirect, Forward, URL rewriting.

## Quick Revision
- Redirect = new request; Forward = server handoff.
- Cookies carry session IDs; secure with `HttpOnly`, `Secure`, `SameSite`.

## Exam Tips
- Diagram request flow for login with session creation and subsequent access.
- List cookie attributes and their security roles.

## Practice Questions
1. Implement session-based authentication using cookies and a servlet filter.
2. Explain why URL rewriting is used and its drawbacks.
3. Contrast GET vs POST with caching and idempotency considerations.
