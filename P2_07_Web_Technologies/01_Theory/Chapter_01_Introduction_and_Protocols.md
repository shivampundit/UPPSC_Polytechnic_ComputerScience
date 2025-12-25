# Chapter 01: Introduction and Protocols

## Objectives
- Explain the client–server web architecture and browser/server roles.
- Describe core internet protocols (DNS, TCP/IP, HTTP/HTTPS).
- Outline web development strategies and tooling.

## Theory

### Web Architecture
- Client (browser) → resolves domain via DNS → connects to server over TCP → sends HTTP request → receives HTTP response → renders HTML/CSS/JS.
- Components: Browser, Web server (Apache/Nginx), Application server (e.g., Node/Java/Python), Database.

### Protocols Governing the Web
- DNS: Translates domain names to IP addresses; caching via TTL; record types (A/AAAA/CNAME/MX/TXT).
- TCP/IP: Reliable transport (TCP) with congestion control; IP addressing/routing.
- HTTP: Stateless request–response; methods (GET/POST/PUT/DELETE), status codes (1xx–5xx), headers, body.
- HTTPS: HTTP over TLS; provides confidentiality, integrity, and authenticity; certificates via CA chain.

### URL Anatomy
- Scheme (http/https), host, port, path, query, fragment.
- Example: https://example.com:443/products?id=5#reviews.

### Web Development Strategies
- Progressive enhancement: baseline HTML/CSS first, add JS features progressively.
- Responsive design: fluid layouts, media queries.
- SPA vs MPA: Single-page apps (client-side routing) vs multi-page (server-rendered).

### Tools & Workflows
- Package managers (npm/pip/maven), bundlers (Webpack/Vite), frameworks (React/Angular/Vue; Spring/Django/Express), version control (Git), CI/CD.

## Key Terms
- DNS, HTTP, HTTPS, URL, SPA/MPA, TLS, Status code, Headers.

## Quick Revision
- HTTP = stateless; HTTPS adds TLS security.
- DNS resolves names; TCP provides reliability.

## Exam Tips
- Draw request–response flow including DNS and TLS handshake.
- Mention status code ranges and common methods.

## Practice Questions
1. Explain steps from entering a URL to page render.
2. Contrast HTTP vs HTTPS with benefits and overheads.
3. Break down a URL into its components with an example.
