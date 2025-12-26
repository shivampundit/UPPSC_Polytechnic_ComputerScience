# Chapter 02: Web Development and Projects

## Objectives
- Plan and scaffold a web project with robust, testable architecture.
- Use DNS, CDN, cloud compute, and observability in deployments.
- Apply RESTful design, versioning, and documentation; compare RPC/GraphQL.

## Theory

### Project Structure & Architecture
- MVC and Layered: presentation → application → domain → data; enforce boundaries via interfaces.
- Hexagonal/Clean architecture: ports/adapters for testability and framework-agnostic core.
- API-first: OpenAPI/Swagger; design for pagination, filtering, sorting; error model (problem+json).
- Configuration: twelve-factor app, environment variables, secrets management, feature flags.

### Client–Server Computing

#### REST (Representational State Transfer)
- **Principles**: Stateless, resource-oriented URIs, standard methods, hypermedia (HATEOAS when applicable).
- **Resource design**: Collections (`/books`) and items (`/books/{id}`); use nouns, not verbs.
- **Methods**: GET (read), POST (create), PUT (replace), PATCH (partial update), DELETE (remove).
- **Versioning**: Header (`Accept: application/vnd.api.v2+json`) or path (`/api/v2/books`); semantic versioning.
- **Pagination**: Cursor-based (`?cursor=xyz`) for consistency; offset (`?page=2&limit=20`) simpler but skips.
- **Filtering/Sorting**: `?status=active&sort=-createdAt` (descending by createdAt).
- **Error model**: RFC 7807 (problem+json): `{"type": "about:blank", "title": "Not Found", "status": 404, "detail": "Book ID 999 not found"}`.
- **Idempotency**: Use idempotency keys (`Idempotency-Key` header) for POST to avoid duplicate creates; track server-side.
- **Rate limiting**: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`; respond 429 when exceeded.

#### RPC and gRPC
- **RPC**: Remote Procedure Call; client invokes server methods as if local.
- **gRPC**: Protocol Buffers (protobuf) for schema; HTTP/2 for transport; supports streaming (client/server/bidirectional).
- **Advantages**: Strong typing, code generation, compact binary, efficient; 7-10x smaller payloads than JSON.
- **Use cases**: Microservices communication, high-throughput systems, polyglot environments.
- **Challenges**: Less human-readable; browser support limited (requires gRPC-Web proxy).

#### GraphQL
- **Single endpoint**: `/graphql`; queries specify exact fields needed.
- **Schema**: Types, queries, mutations, subscriptions; introspection for tooling.
- **N+1 problem**: Naive resolvers fetch per-item; use DataLoader for batching.
- **Caching**: GET + persisted queries for HTTP caching; Apollo Client for normalized cache.
- **Use cases**: Mobile/web clients needing flexible queries; BFF (Backend-for-Frontend) pattern.

#### WebSockets and Server-Sent Events
- **WebSocket**: Full-duplex; upgrade from HTTP; use for chat, collaborative editing, gaming.
  - Frame types: text/binary/ping/pong/close.
  - Auth: Send token in initial HTTP upgrade or first message.
  - Backpressure: Pause sending if client buffer full.
- **SSE (Server-Sent Events)**: Unidirectional server→client; text-based (event-stream).
  - Simpler than WebSocket; automatic reconnection; use for live feeds, notifications.
  - Example: `data: {"msg":"hello"}\n\n`.

### Internet Services & Tools

#### Hosting and Infrastructure
- **Static hosting**: S3 (AWS), Cloud Storage (GCP), Blob (Azure), Netlify, Vercel; serve HTML/CSS/JS/assets.
- **Dynamic compute**: VMs (EC2/Compute Engine), containers (ECS/GKE/AKS), serverless (Lambda/Cloud Functions).
- **Reverse proxies**: Nginx, HAProxy; terminate TLS, load balance, cache, rate limit.
- **Load balancers**: L4 (TCP/UDP) or L7 (HTTP); algorithms: round-robin, least-connections, IP-hash.
- **Auto-scaling**: Horizontal (add instances) based on CPU/memory/request rate; vertical (bigger instances) for stateful workloads.

#### DNS Management
- **Records**: A/AAAA (IP), CNAME (alias, not for apex), ALIAS/ANAME (cloud-specific apex support), MX (mail), TXT (verification, SPF, DKIM).
- **TTL**: Balance freshness vs query load; 300-3600s typical; lower for changes, higher for stability.
- **Health checks**: Route53/Cloud DNS monitor endpoints; failover to healthy regions.
- **Geo-routing**: Direct users to nearest region; latency-based or geolocation policies.

#### CDN (Content Delivery Network)
- **Architecture**: Edge POPs (Points of Presence) worldwide; cache content closer to users.
- **Benefits**: Reduce TTFB (50-200ms savings), offload origin (90%+ cache hit ratio), DDoS protection.
- **Cache behavior**: Respect `Cache-Control`; override with CDN config; purge/invalidate on updates.
- **Cache keys**: URL + query strings (selective); `Vary` headers; cookie/device type segmentation.
- **Features**: Image optimization (WebP/AVIF conversion, resizing), compression (gzip/br), TLS termination, WAF (Web Application Firewall).
- **Popular**: Cloudflare, CloudFront (AWS), Cloud CDN (GCP), Azure CDN, Fastly, Akamai.

#### Observability and Monitoring
- **Metrics**: Latency (p50, p95, p99), throughput (req/sec), error rate (4xx/5xx %), saturation (CPU/mem/disk).
- **SLI/SLO/SLA**: Service Level Indicator (metric), Objective (target, e.g., 99.9% uptime), Agreement (contract).
- **Tracing**: OpenTelemetry, Jaeger, Zipkin; track request across services; spans with parent-child relationships.
- **Logging**: Structured JSON logs; centralized aggregation (ELK, Splunk, Datadog); correlation IDs.
- **Alerting**: Threshold-based or anomaly detection; PagerDuty, Opsgenie for on-call.
- **Dashboards**: Grafana, Kibana; visualize RED (Rate, Errors, Duration) or USE (Utilization, Saturation, Errors).

### Build & Workflow

#### Environments and Configuration
- **Environments**: dev (local), test (CI), stage (pre-prod replica), prod (live); isolate data and secrets.
- **Twelve-factor app**: Codebase (one repo), dependencies (explicit), config (env vars), backing services (attached resources), build/release/run (strict separation), processes (stateless), port binding, concurrency (scale out), disposability (fast startup/shutdown), dev/prod parity, logs (streams), admin processes.
- **Secrets management**: Vaults (HashiCorp Vault, AWS Secrets Manager); never commit secrets; rotate regularly.
- **Feature flags**: Toggle features without deploy; gradual rollouts; A/B testing; use systems like LaunchDarkly, Unleash.

#### Quality Gates and CI/CD
- **Linters/Formatters**: ESLint, Prettier (JS); Checkstyle, SpotBugs (Java); enforce code style.
- **Testing pyramid**: Unit tests (fast, many), integration tests (moderate), e2e tests (slow, few).
- **Code coverage**: Aim 70-90%; focus on critical paths; tools: Jest, JaCoCo, coverage.py.
- **CI pipeline**: Trigger on push/PR; lint → test → build → security scan → artifact storage.
- **CD strategies**:
  - **Blue/Green**: Two identical environments; switch traffic atomically; instant rollback.
  - **Canary**: Route 5-10% traffic to new version; monitor metrics; gradual increase or abort.
  - **Rolling**: Update instances one-by-one; slower but less resource overhead.
- **Rollback**: Automated triggers (error rate spike, latency p99 threshold); manual override.

#### Frontend Build Optimization
- **Bundlers**: Vite (fast dev with ESM), Webpack (mature, configurable); Rollup, esbuild (speed).
- **Code-splitting**: Lazy-load routes/components; reduce initial bundle (target <200KB gzipped).
- **Tree-shaking**: Remove unused code; requires ESM `"sideEffects": false` in package.json.
- **Resource hints**: `<link rel="preconnect">` (early DNS+TCP), `<link rel="dns-prefetch">`, `<link rel="preload">` (critical resources), `<link rel="prefetch">` (future navigation).
- **Asset optimization**: Minify JS/CSS; optimize images (WebP/AVIF, responsive images with `<picture>`); font subsetting.

## Key Terms
- Clean architecture, OpenAPI, REST, gRPC, GraphQL, WebSocket/SSE, CDN, IaC, CI/CD, Canary.

## Quick Revision
- REST resources/stateless; gRPC for service-to-service; GraphQL for flexible queries.
- CDN offloads static; use canary/blue–green for safe rollouts.

## Exam Tips
- Sketch a 3-tier + CDN + DB cache; annotate data and control flow.
- Compare REST vs gRPC vs GraphQL for a specific scenario.

## Practice Questions
1. Design a REST API for a library: define resources (/books, /authors, /loans), methods, status codes, pagination, filtering, and error responses.
2. Compare gRPC vs REST for microservice A calling B 10,000 times/sec with 1KB payloads; consider latency, serialization cost, and tooling.
3. Propose a CDN caching strategy for: (a) frequently updated news site, (b) e-commerce product images, (c) API responses. Include TTL, invalidation, and cache keys.
4. Design an observability dashboard for a web service: choose SLIs (latency p95, error rate, throughput), set SLOs (99.9% <200ms, <0.1% errors), and alert thresholds.
5. Implement a canary deployment: traffic split (5%→50%→100%), success metrics (error rate <0.5%, latency p95 <150ms), rollback conditions, and timeline.
6. Explain the twelve-factor app principles and apply to a Node.js API: config management, stateless processes, logging, and disposability.
