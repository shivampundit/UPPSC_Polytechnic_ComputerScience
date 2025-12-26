# Flowcharts Summary

## URL→DNS→TLS→HTTP→Render
1) Parse URL; 2) DNS resolve; 3) TCP/QUIC connect; 4) TLS handshake; 5) Send HTTP request; 6) Receive HTML; 7) Parse/build DOM; 8) Fetch subresources; 9) Layout; 10) Paint/composite.

## ETag Revalidation
1) Initial GET → receive `ETag`.
2) Subsequent GET with `If-None-Match`.
3) If unchanged → 304; else 200 with new body and `ETag`.

## Post/Redirect/Get (PRG)
1) Client POST form.
2) Server processes and sets success state.
3) Respond with 303/302 redirect to GET URL.
4) Client GET; safe to refresh without resubmitting.

## CORS Preflight
1) Browser detects non-simple request.
2) Send OPTIONS preflight.
3) Server responds with `Access-Control-Allow-*`.
4) If allowed, send actual request.

## Auth Filter (Servlet)
1) Intercept request.
2) Check session/JWT.
3) If valid → continue; else redirect to login/return 401.

## Session Creation & Validation
1) Login POST → verify credentials.
2) Create session/JWT; set cookie/Authorization.
3) On subsequent requests, validate token/session; rotate as needed.

## XML Parsing Choice
1) Need random access? → DOM.
2) Large stream? → SAX.
3) Streaming with control? → StAX.
