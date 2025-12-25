# Chapter 02: Web Development and Projects

## Objectives
- Plan and scaffold a web project with clear architecture.
- Use internet services/tools (hosting, DNS, CDNs) in deployments.
- Apply client–server computing patterns (RESTful APIs, MVC).

## Theory

### Project Structure & Architecture
- MVC: Model (data), View (UI), Controller (logic/routing).
- Layered architecture: presentation → application → data.
- API-first design: define endpoints and contracts; use OpenAPI.

### Client–Server Computing
- REST: Resource-oriented URIs, standard methods, statelessness; representations (JSON/XML).
- RPC/gRPC: Procedure calls with protobuf; efficient binary transport.
- WebSockets: Full-duplex real-time communication.

### Internet Services & Tools
- Hosting: Shared/VPS/cloud (AWS/Azure/GCP); static hosting (S3/Netlify/Vercel).
- DNS management: Registrar, nameservers, records; propagation.
- CDN: Edge caching to reduce latency; cache keys, TTLs, invalidation.
- Monitoring/Logging: Metrics (latency, error rate), tracing, log aggregation.

### Build & Workflow
- Environments: dev/test/stage/prod; config via environment variables.
- Tooling: linters, formatters, tests (unit/integration), CI pipelines.

## Key Terms
- MVC, REST, WebSocket, CDN, OpenAPI, Environment, CI/CD.

## Quick Revision
- REST = stateless resources; WebSocket = real-time.
- CDNs cache at the edge; DNS maps domains.

## Exam Tips
- Sketch high-level architecture for a typical web app.
- List pros/cons of REST vs RPC for a use case.

## Practice Questions
1. Design a REST API for a library system with key endpoints.
2. Explain how a CDN reduces page load time with an example.
3. Outline CI/CD steps for deploying a web app safely.
