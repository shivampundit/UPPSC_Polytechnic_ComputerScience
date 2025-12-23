# MCQs: Web Interface to DBMS

## Level 1 — Basic
1) Three-tier architecture includes:
	A. Client, Server, Database  B. Presentation, Application Logic, Database  C. Two tiers  D. No tiers
	Answer: B
	Explanation: Separates UI, business logic, and data layers for scalability.

2) SQL injection attacks exploit:
	A. Weak passwords  B. Unsanitized user input in SQL queries  C. Encryption  D. Firewall
	Answer: B
	Explanation: Concatenating user input into SQL allows malicious code execution.

3) Prepared statements prevent injection by:
	A. Concatenation  B. Parameterization, separating SQL from data  C. No queries  D. Encryption only
	Answer: B
	Explanation: Parameters safely bound, preventing malicious SQL injection.

4) Connection pooling benefits:
	A. Slower connections  B. Reuses connections, reducing overhead  C. No connections  D. Single connection
	Answer: B
	Explanation: Pool maintains ready connections, avoiding costly creation/teardown.

5) Session state in web apps:
	A. Always in database  B. Can be in memory, database, or distributed cache  C. Not needed  D. Client only
	Answer: B
	Explanation: Sessions store user-specific data across requests.

## Level 2 — Intermediate
6) RESTful API uses:
	A. SOAP only  B. HTTP methods (GET, POST, PUT, DELETE)  C. RPC only  D. No HTTP
	Answer: B
	Explanation: REST leverages HTTP verbs for CRUD operations on resources.

7) JSON (JavaScript Object Notation) is:
	A. Binary format  B. Text-based data interchange format  C. SQL dialect  D. Markup language
	Answer: B
	Explanation: JSON represents structured data, widely used in web APIs.

8) AJAX enables:
	A. Page reload  B. Asynchronous data fetching without full page refresh  C. No interactivity  D. Static only
	Answer: B
	Explanation: AJAX updates page parts dynamically, improving user experience.

9) CORS (Cross-Origin Resource Sharing) controls:
	A. File access  B. Browser's cross-domain HTTP requests  C. Database access  D. No control
	Answer: B
	Explanation: CORS headers permit or restrict API access from different origins.

10) ORM (Object-Relational Mapping) in web frameworks:
	A. Manual SQL only  B. Maps objects to tables, abstracts SQL  C. NoSQL only  D. No mapping
	Answer: B
	Explanation: ORMs like Django ORM, Hibernate simplify database interaction.

## Level 3 — Advanced
11) N+1 query problem in ORMs:
	A. Optimal  B. Loading list causes N additional queries for relations  C. No issue  D. Single query
	Answer: B
	Explanation: Eager loading or select_related/prefetch_related fixes N+1.

12) Keyset pagination (cursor-based):
	A. Offset-based  B. Uses last record's key for stable pagination  C. Random  D. No pagination
	Answer: B
	Explanation: Keyset avoids drift and performs well on large offsets.

13) JWT (JSON Web Token) for authentication:
	A. Session cookies only  B. Self-contained token with claims, signed  C. No auth  D. Database lookup always
	Answer: B
	Explanation: JWT enables stateless authentication, reducing database lookups.

14) Rate limiting in APIs:
	A. No limits  B. Restricts request count per time window  C. Unlimited  D. Client-side only
	Answer: B
	Explanation: Protects backend from abuse, DoS; enforced via middleware or API gateway.

15) GraphQL allows:
	A. Fixed queries  B. Clients to specify exact fields needed  C. No queries  D. SQL only
	Answer: B
	Explanation: GraphQL reduces over/under-fetching by customizable queries.

16) Caching strategy - Cache-Aside:
	A. No cache  B. App checks cache, loads from DB on miss, writes to cache  C. Write-through only  D. No DB
	Answer: B
	Explanation: Lazy-loading pattern; cache populated on demand.

17) Write-through caching:
	A. Cache only  B. Writes to cache and DB synchronously  C. No writes  D. Asynchronous only
	Answer: B
	Explanation: Ensures cache consistency but adds write latency.

18) CDN (Content Delivery Network) caches:
	A. Database queries  B. Static assets geographically close to users  C. SQL  D. Nothing
	Answer: B
	Explanation: CDN reduces latency for images, scripts, CSS by edge caching.

19) Database connection leaks cause:
	A. Faster queries  B. Exhaustion of connection pool  C. No issues  D. Better performance
	Answer: B
	Explanation: Failing to close connections depletes pool and exhausts database server resources, causing timeouts and preventing new connections.

20) Horizontal scaling (sharding) for databases:
	A. Vertical only  B. Distributes data across multiple servers  C. Single server  D. No scaling
	Answer: B
	Explanation: Sharding partitions data by key ranges, hashes, or geography.

21) Idempotent API requests:
	A. Different results  B. Same effect when repeated  C. Not allowed  D. Single use
	Answer: B
	Explanation: GET, PUT, DELETE are idempotent; POST typically not.

22) API versioning strategies include:
	A. No versioning  B. URL path, query param, or header-based versioning  C. Random  D. Single version
	Answer: B
	Explanation: Versioning manages backward compatibility (e.g., /api/v1/users).

23) Health check endpoints:
	A. Not needed  B. Monitor service availability and database connectivity  C. No monitoring  D. Debug only
	Answer: B
	Explanation: /health or /status endpoints enable automated monitoring and load balancer decisions.

24) Circuit breaker pattern:
	A. No failures  B. Prevents cascading failures by stopping calls to failing service  C. Always retry  D. No pattern
	Answer: B
	Explanation: Opens circuit after threshold failures, protecting system.

25) Database read replicas:
	A. Write-heavy  B. Offload read queries, scale horizontally  C. No reads  D. Single instance
	Answer: B
	Explanation: Replicas handle SELECT queries, reducing primary load.
