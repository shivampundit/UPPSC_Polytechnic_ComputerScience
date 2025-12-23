# MCQs: DBMS Concepts and Architecture

## Level 1 — Basic
1) The query optimizer:
	A. Executes data file writes  B. Chooses efficient query plans  C. Parses SQL only  D. Manages user privileges
	Answer: B
	Explanation: Optimizer selects execution plan from alternatives.

2) The buffer manager:
	A. Resolves deadlocks  B. Manages in-memory pages  C. Schedules backups  D. Parses SQL
	Answer: B
	Explanation: Caches disk pages and handles replacement policies.

3) Three-tier architecture adds:
	A. More direct DB access  B. App server layer  C. File system layer  D. Catalog-only layer
	Answer: B
	Explanation: Client → App server → DB server.

4) The system catalog stores:
	A. OS users  B. Table schemas and stats  C. Only data pages  D. Temporary files
	Answer: B
	Explanation: Metadata for planning and enforcement.

5) In cost-based optimization, crucial inputs are:
	A. IP addresses  B. Statistics and histograms  C. Table comments  D. User roles
	Answer: B
	Explanation: Cardinality and distribution drive cost estimates.

## Level 2 — Intermediate
6) Transaction manager ensures:
	A. Caching  B. ACID properties  C. Parsing  D. Index builds only
	Answer: B
	Explanation: Atomicity, Consistency, Isolation, Durability.

7) Write-ahead log guarantees:
	A. No logging  B. Log before data page flush  C. Data before log  D. Random writes
	Answer: B
	Explanation: WAL ordering enables recovery.

8) Query planner transforms SQL to:
	A. Machine code  B. Relational algebra plan  C. JSON  D. Bytecode only
	Answer: B
	Explanation: Plans in algebra/tree form.

9) Heuristic optimization includes:
	A. Random reorder  B. Selection/projection pushdown  C. Disable indexes  D. Increase page size
	Answer: B
	Explanation: Basic rewrites reduce intermediate sizes.

10) The storage manager handles:
	A. Physical layout, files/pages/extents  B. Window functions  C. Roles  D. HTTP sessions
	Answer: A
	Explanation: Manages on-disk structures.

## Level 3 — Advanced
11) ARIES recovery phases are:
	A. Redo only  B. Analysis, Redo, Undo  C. Backup, Restore  D. Parse, Plan, Execute
	Answer: B
	Explanation: Standard WAL-based recovery algorithm steps.

12) Cost model considers:
	A. CPU/IO costs, selectivity, join cardinalities  B. UI latency  C. IPs  D. Colors
	Answer: A
	Explanation: Estimates drive choice of join order and methods.

13) Connection pooling helps by:
	A. Creating connections per request  B. Reusing connections  C. Disabling auth  D. Locking tables
	Answer: B
	Explanation: Reduces overhead and caps DB connections.

14) The catalog supports permissions by:
	A. Roles/privilege tables  B. File ACLs only  C. OS only  D. None
	Answer: A
	Explanation: Grants stored and enforced at query time.

15) Adaptive query plans adjust based on:
	A. Actual runtime statistics  B. Static costs only  C. None  D. Page size
	Answer: A
	Explanation: Some engines re-optimize using feedback.
