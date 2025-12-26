# Tables Summary

## TLS 1.3 Cipher Suites
| Suite | Encryption | AEAD | Key Exchange | Notes |
|---|---|---|---|---|
| TLS_AES_128_GCM_SHA256 | AES-128 | GCM | ECDHE | Mandatory |
| TLS_AES_256_GCM_SHA384 | AES-256 | GCM | ECDHE | Stronger |
| TLS_CHACHA20_POLY1305_SHA256 | ChaCha20 | Poly1305 | ECDHE | Mobile-optimized |

## HTTP/2 Frame Types
| Type | Purpose | Notes |
|---|---|---|
| DATA | Payload | Stream data |
| HEADERS | Request/response headers | HPACK compressed |
| PRIORITY | Stream priority | Weight + dependency |
| RST_STREAM | Cancel stream | Error or client abort |
| SETTINGS | Connection params | Max streams, window size |
| PUSH_PROMISE | Server push | Deprecated in practice |
| PING | Keep-alive | Round-trip time |
| GOAWAY | Graceful close | Highest stream ID |
| WINDOW_UPDATE | Flow control | Per-stream/connection |
| Version | Transport | Key Features | Pros | Cons |
|---|---|---|---|---|
| HTTP/1.1 | TCP | Keep-alive, pipelining | Ubiquitous | HOL blocking, many TCP conns |
| HTTP/2 | TCP | Multiplexing, HPACK, binary framing | Fewer conns, better perf | TCP HOL remains |
| HTTP/3 | QUIC (UDP) | Multiplexing without TCP HOL, 0-RTT | Better latency, mobility | Middlebox/proxy support maturing |

## Methods, Safety, Idempotency
| Method | Safe | Idempotent | Typical Use |
|---|---|---|---|
| GET | Yes | Yes | Fetch resource |
| HEAD | Yes | Yes | Metadata only |
| POST | No | No | Create/process action |
| PUT | No | Yes | Replace resource |
| PATCH | No | No | Partial update |
| DELETE | No | Yes | Remove resource |

## Status Codes Highlights
| Class | Examples | Meaning |
|---|---|---|
| 2xx | 200, 201, 204 | Success / created / no content |
| 3xx | 301, 302, 304, 307/308 | Redirects / cached |
| 4xx | 400, 401, 403, 404, 409, 422 | Client errors |
| 5xx | 500, 502, 503, 504 | Server errors |

## REST vs gRPC vs GraphQL
| Aspect | REST | gRPC | GraphQL |
|---|---|---|---|
| Contract | OpenAPI | Protobuf | Schema |
| Transport | HTTP/1.1/2/3 | HTTP/2 | HTTP |
| Style | Resource | RPC | Query-based |
| Strength | Caching, human-friendly | Fast, typed, streaming | Flexible queries |
| Challenge | Over/under-fetch | Browser support | Caching, N+1 |

## Redirect vs Forward
| Aspect | Redirect | Forward |
|---|---|---|
| Who | Client re-requests | Server internal |
| URL | Changes | Same |
| Scope | No request attrs | Request attrs kept |
| Use | PRG, external | Post-validate to view |

## Cookies and Attributes
| Attribute | Purpose | Notes |
|---|---|---|
| Secure | HTTPS only | Prevents MITM on cookies |
| HttpOnly | JS can’t read | Mitigates XSS theft |
| SameSite | CSRF control | Lax/Strict/None |
| Domain/Path | Scope | Limit exposure |
| Max-Age/Expires | Lifetime | Session vs persistent |

## Sessions vs JWTs
| Aspect | Server Session | JWT (stateless) |
|---|---|---|
| Storage | Server-side store | Client token |
| Revocation | Easy (invalidate) | Hard (needs blacklist/short TTL) |
| Size | Small cookie | Token may be large |
| Scaling | Sticky or distributed store | No server state |

## XML Parsers
| Parser | Model | Pros | Cons |
|---|---|---|---|
| DOM | Tree | Easy modify/query | Memory heavy |
| SAX | Push stream | Low memory | Complex handlers |
| StAX | Pull stream | Controlled iteration | More code than DOM |

## Servlet vs Spring MVC
| Aspect | Servlet | Spring MVC |
|---|---|---|
| Routing | Manual | Annotations, flexible |
| DI | Manual | Built-in IoC |
| Testing | Lower-level | MockMVC, slices |

## Event Loop Queues
| Queue | Contents | Priority | Examples |
|---|---|---|---|
| Call Stack | Sync execution | Highest | Functions |
| Microtask | Promise callbacks | After stack | .then, queueMicrotask |
| Macrotask | Async I/O/timers | After microtasks | setTimeout, UI events |
| Render | Paint/composite | After tasks | 60fps (16.67ms) |
| Aspect | WebSocket | Server-Sent Events (SSE) |
|---|---|---|
| Direction | Bi-directional | Server → Client |
| Transport | TCP (HTTP upgrade) | HTTP |
| Use | Chat, games | Live feeds, notifications |

## Caching Headers
| Header | Purpose | Example |
|---|---|---|
| Cache-Control | Freshness policy | max-age=600, public |
| ETag | Revalidation token | W/"abc123" |
| Last-Modified | Revalidation time | Tue, 20 Jun 2023 10:00:00 GMT |
| Vary | Cache key dims | Accept-Encoding |
