# Chapter 20: Case Studies of Commercial DBMS

## 1. Chapter Objective
Compare popular DBMSs by architecture, features, SQL dialects, indexing, concurrency, replication, and ecosystem to inform platform selection for OLTP, analytics, and specialized workloads.

## 2. Coverage
- Engines: MySQL/MariaDB, PostgreSQL, Oracle, SQL Server
- Non-relational: MongoDB (document), Cassandra (column-family), Neo4j (graph)
- Topics: MVCC, indexing, partitioning, replication/clustering, extensions, tooling

## 3. Introduction
There is no universal “best” DBMS—fit depends on workload shape, operational maturity, licensing, and team skills. OLTP favors low-latency transactions and secondary indexing; analytics favors columnar formats and MPP architectures; graph workloads need native traversal operators.

## 4. Core Theory & Comparisons

### A. Feature Matrix (High-level)
| DBMS | License | MVCC | Partitioning | Replication | Stored Procs | Extensions |
|---|---|---|---|---|---|---|
| MySQL (InnoDB) | GPL/Commercial | Yes | Range/Hash (InnoDB partitions) | Async semi-sync | Yes | Limited |
| MariaDB | GPL | Yes | Similar to MySQL | Galera (cluster) | Yes | Some (columnstore) |
| PostgreSQL | OSS (PostgreSQL) | Yes (snapshot) | Declarative partitioning | Streaming, logical | PL/pgSQL + | Rich (PostGIS, FDW) |
| Oracle | Commercial | Yes | Advanced subpartitioning | Data Guard, RAC | PL/SQL | Extensive |
| SQL Server | Commercial | Snapshot isolation | Partitioned tables | AGs, replication | T-SQL | CLR/PolyBase |
| MongoDB | SSPL | WiredTiger MVCC-ish | Sharding | Replica sets | JS functions | Aggregation pipeline |
| Cassandra | Apache | Tunable consistency | Hash (consistent) | Multi-DC | N/A | UDF/UDA |
| Neo4j | GPL/Commercial | N/A | Sharding (enterprise) | Cluster | Procedures | APOC |

### B. SQL Dialect Differences
```sql
-- PostgreSQL string aggregation
SELECT dept, string_agg(name, ',') FROM student GROUP BY dept;

-- MySQL equivalent
SELECT dept, GROUP_CONCAT(name) FROM student GROUP BY dept;

-- SQL Server top-N
SELECT TOP 10 * FROM student ORDER BY gpa DESC;

-- PostgreSQL top-N
SELECT * FROM student ORDER BY gpa DESC LIMIT 10;
```

### C. Indexing Capabilities
- MySQL/MariaDB: B+Tree, Hash (MEMORY), Fulltext (InnoDB), Spatial (InnoDB)
- PostgreSQL: B-Tree, Hash, GiST, SP-GiST, GIN, BRIN; partial and expression indexes
- Oracle: B-Tree, Bitmap, Function-based, Index-organized tables
- SQL Server: Clustered/non-clustered, columnstore, filtered indexes
- MongoDB: Single, compound, multikey, text, geo; TTL indexes
- Cassandra: Primary-key driven; secondary indexes limited; materialized views
- Neo4j: B-tree style indexes on node/relationship properties

### D. Concurrency Models
- MySQL InnoDB: MVCC; REPEATABLE READ default; gap locks; next-key locking
- PostgreSQL: MVCC snapshots; READ COMMITTED default; SERIALIZABLE via SSI
- Oracle: Read consistency with undo; highly tuned concurrency
- SQL Server: Lock-based default; optional snapshot isolation
- MongoDB: Document-level locks; wiredtiger engine; multi-document transactions supported
- Cassandra: LWT (Paxos) for conditional updates; eventual consistency by design
- Neo4j: ACID within single instance; causal clustering for scaling reads

### E. Replication & HA
- MySQL: Async/semi-sync replication; Group Replication; InnoDB Cluster
- MariaDB: Galera Cluster for multi-master
- PostgreSQL: Streaming replication, logical replication, failover tooling (Patroni)
- Oracle: Data Guard (physical/logical standby), RAC (shared-disk cluster)
- SQL Server: Always On Availability Groups, log shipping, replication
- MongoDB: Replica sets, sharding with mongos/Config servers
- Cassandra: Peer-to-peer multi-DC replication; hinted handoff, repair
- Neo4j: Clustering; read replicas, causal consistency

## 5. Definitions & Key Terms
- MVCC: Multiversion concurrency control enabling non-blocking reads
- Columnstore: Columnar storage for analytics (SQL Server, MariaDB plugin)
- BRIN Index: Block-range index for very large tables (PostgreSQL)
- RAC: Oracle Real Application Clusters; active-active instances on shared storage
- Logical Replication: Replicate row changes as logical messages (PostgreSQL)

## 6. Visuals
```
										OLTP vs Analytics Fit

OLTP (row, indexes)        Hybrid            Analytics (column, MPP)
MySQL/Postgres/SQLSrv  ─────────────▶  Oracle/Extensions   ─────────▶  Columnstore/BigQuery
```

## 7. Worked Examples

### 7.1 PostgreSQL partitioned table
```sql
CREATE TABLE events (
	id bigserial PRIMARY KEY,
	ts timestamptz NOT NULL,
	payload jsonb NOT NULL
) PARTITION BY RANGE (ts);

CREATE TABLE events_y2025m12 PARTITION OF events
	FOR VALUES FROM ('2025-12-01') TO ('2026-01-01');

CREATE INDEX ON events_y2025m12 (ts);
```

### 7.2 SQL Server columnstore for analytics
```sql
CREATE TABLE sales (
	sale_id INT IDENTITY PRIMARY KEY,
	region NVARCHAR(50),
	amount DECIMAL(12,2),
	ts DATETIME2
);
CREATE CLUSTERED COLUMNSTORE INDEX cci_sales ON sales;
```

### 7.3 MySQL generated column + index
```sql
CREATE TABLE orders (
	id BIGINT PRIMARY KEY,
	total DECIMAL(10,2),
	status VARCHAR(20),
	created_at DATETIME,
	yyyymm INT GENERATED ALWAYS AS (YEAR(created_at)*100 + MONTH(created_at)) STORED,
	INDEX idx_orders_yyyymm (yyyymm)
) ENGINE=InnoDB;
```

## 8. Practice Questions
- Pick a stack for: high-write OLTP with simple queries and strong tooling
- Design a geo-enabled app with PostGIS and draw index strategy
- Plan sharding for a multi-tenant SaaS on MongoDB or Cassandra; discuss partition keys
- Compare SERIALIZABLE behavior in Postgres vs SQL Server snapshot

## 9. Common Misconceptions
- “MySQL can’t do advanced SQL” → InnoDB + recent versions support CTEs, window functions
- “Postgres is always slower than commercial DBs” → Often competitive with proper indexes
- “Columnstore is always better” → Great for analytics, not for many OLTP patterns
- “MongoDB is schema-less so schema design is irrelevant” → Document design is critical

## 10. Quick Revision
- Choose DBMS by workload: OLTP vs analytics vs graph
- Check concurrency model defaults; tune isolation accordingly
- Use the ecosystem: extensions (PostGIS), columnstore, partitioning
- Replication options affect RPO/RTO and topology choices

## 11. Resources
- Vendor docs: MySQL/MariaDB, PostgreSQL, Oracle, SQL Server
- MongoDB, Cassandra, Neo4j official guides
- Benchmarks require realism: data size, query mix, concurrency
