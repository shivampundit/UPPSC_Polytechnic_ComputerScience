# Diagram Descriptions Summary

## URL to Render Lifecycle
User enters URL → DNS resolve → TCP/QUIC + TLS handshake → HTTP request → HTML response → parse HTML → fetch CSS/JS/images → construct DOM/CSSOM → layout → paint → composite. Show parallel subresource fetches and HTTP/2 multiplexing.

## TLS 1.3 Handshake (Simplified)
ClientHello (cipher suites, key share) → ServerHello (key share), certificate, Finished → Client Finished → encrypted app data. Emphasize forward secrecy (ECDHE) and reduced round trips.

## HTTP/2 Multiplexing
Single TCP connection with multiple streams; frames interleave; header compression (HPACK). Contrast with HTTP/1.1 multiple connections and head-of-line blocking.

## CDN at the Edge
Client → Edge POP (TLS termination, cache) → Origin if miss; responses cached by policy (Cache-Control, s-maxage). Include invalidation path and image optimization.

## MVC with Servlet/JSP
Request → Front Controller/Servlet → Services/DAO → Model → JSP view (EL/JSTL) → Response. Show forward (server-side) vs redirect (client-side) paths.

## Servlet Lifecycle
Container loads → `init()` once → `service()` per request (multi-threaded) → `destroy()` on shutdown. Filters wrap requests; listeners observe lifecycle events.

## Session Creation Flow
Login POST → authenticate → create server session/JWT → set cookie (Secure, HttpOnly, SameSite) → subsequent requests include cookie/Authorization → server validates session/token.

## CORS Preflight
Browser sends OPTIONS with `Access-Control-Request-Method/Headers` → server replies with `Access-Control-Allow-*` → browser proceeds with actual request if allowed.
