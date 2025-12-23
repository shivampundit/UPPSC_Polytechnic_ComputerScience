# MCQs: Case Studies of Commercial DBMS

## Level 1 — Basic
1) PostgreSQL is:
	A. Commercial  B. Open-source object-relational DBMS  C. NoSQL  D. File system
	Answer: B
	Explanation: PostgreSQL is ACID-compliant, extensible, open-source RDBMS.

2) MySQL is widely used for:
	A. NoSQL  B. Web applications, LAMP stack  C. Graph databases  D. Mainframes
	Answer: B
	Explanation: MySQL is popular for web backends due to speed and ease.

3) Oracle Database is known for:
	A. Lightweight  B. Enterprise features, scalability, high availability  C. Simple only  D. Open-source
	Answer: B
	Explanation: Oracle offers RAC, partitioning, advanced security, analytics.

4) Microsoft SQL Server runs on:
	A. Linux only  B. Windows (and Linux since 2017)  C. macOS only  D. No OS
	Answer: B
	Explanation: SQL Server is cross-platform since version 2017.

5) SQLite is:
	A. Server-based  B. Serverless, embedded database  C. Distributed  D. Cloud only
	Answer: B
	Explanation: SQLite is file-based, no separate server process.

## Level 2 — Intermediate
6) InnoDB storage engine in MySQL provides:
	A. No transactions  B. ACID transactions, foreign keys, crash recovery  C. MyISAM only  D. No storage
	Answer: B
	Explanation: InnoDB is default transactional engine with MVCC.

7) PostgreSQL supports:
	A. Relational only  B. JSONB, arrays, full-text search, GIS (PostGIS)  C. No extensions  D. Simple types
	Answer: B
	Explanation: PostgreSQL is extensible with rich data types and indexes.

8) Oracle RAC (Real Application Clusters):
	A. Single instance  B. Multiple instances accessing shared storage for HA  C. No clustering  D. NoSQL
	Answer: B
	Explanation: RAC provides high availability and load balancing.

9) SQL Server's tempdb is used for:
	A. User data  B. Temporary objects, sort operations  C. Permanent storage  D. Logs only
	Answer: B
	Explanation: tempdb stores temporary tables, intermediate query results.

10) MongoDB is:
	A. Relational  B. NoSQL document database  C. Key-value  D. Graph
	Answer: B
	Explanation: MongoDB stores BSON (Binary JSON) documents, providing schema flexibility.

## Level 3 — Advanced
11) PostgreSQL MVCC (Multi-Version Concurrency Control):
	A. Locking only  B. Readers don't block writers, writers don't block readers  C. No concurrency  D. Pessimistic
	Answer: B
	Explanation: MVCC maintains tuple versions for non-blocking reads.

12) MySQL Replication:
	A. Single server  B. Master-slave for read scaling and HA  C. No replication  D. Write replicas
	Answer: B
	Explanation: Replicas serve reads; promotes on master failure.

13) Oracle Partitioning:
	A. No partitions  B. Divides large tables into smaller pieces for performance  C. Single table  D. No benefit
	Answer: B
	Explanation: Partition pruning improves query speed; easier maintenance.

14) SQL Server Always On Availability Groups:
	A. No HA  B. Synchronous/asynchronous replication for HA and DR  C. Single instance  D. No replication
	Answer: B
	Explanation: Always On provides automatic failover and read replicas.

15) PostgreSQL Extensions like PostGIS:
	A. Not allowed  B. Add geospatial types and functions  C. Core only  D. No extensions
	Answer: B
	Explanation: Extensions enhance capabilities (full-text, geospatial, time-series).

16) MySQL Group Replication:
	A. No groups  B. Multi-master replication with conflict resolution  C. Single master  D. No replication
	Answer: B
	Explanation: Group replication provides fault tolerance and automatic failover.

17) Oracle Exadata:
	A. Software only  B. Engineered system combining hardware and software  C. Open-source  D. No optimization
	Answer: B
	Explanation: Exadata is high-performance database appliance.

18) SQL Server Columnstore indexes:
	A. Row-based  B. Columnar storage for analytics workloads  C. B-tree only  D. No indexes
	Answer: B
	Explanation: Columnstore compresses and scans columns efficiently for OLAP.

19) PostgreSQL vs MySQL transaction isolation default:
	A. Both Read Uncommitted  B. PostgreSQL RC, MySQL Repeatable Read  C. Both Serializable  D. No isolation
	Answer: B
	Explanation: Different defaults affect behavior (phantoms, etc.).

20) SQLite use cases:
	A. Enterprise servers  B. Mobile apps, embedded systems, testing  C. Distributed only  D. Big data
	Answer: B
	Explanation: SQLite excels in single-user, local data scenarios.

21) Oracle Autonomous Database:
	A. Manual tuning  B. Self-driving, self-securing, self-repairing via ML  C. No automation  D. Legacy only
	Answer: B
	Explanation: Autonomous features reduce DBA overhead using AI.

22) MySQL vs PostgreSQL licensing:
	A. Both proprietary  B. MySQL GPL/Commercial, PostgreSQL PostgreSQL License (permissive)  C. No license  D. Same license
	Answer: B
	Explanation: PostgreSQL more permissive; MySQL dual-licensed (Oracle).

23) SQL Server Integration Services (SSIS):
	A. Query tool  B. ETL platform for data integration  C. No ETL  D. Monitoring only
	Answer: B
	Explanation: SSIS extracts, transforms, loads data across sources.

24) PostgreSQL logical replication:
	A. Physical only  B. Row-level replication with filtering, multi-master potential  C. No replication  D. Snapshot only
	Answer: B
	Explanation: Logical replication streams changes at tuple level, flexible.

25) Choosing DBMS considerations:
	A. Random  B. Workload type, scalability, cost, ecosystem, expertise  C. No factors  D. Single option
	Answer: B
	Explanation: Decision depends on OLTP vs OLAP, HA needs, licensing, team skills.
