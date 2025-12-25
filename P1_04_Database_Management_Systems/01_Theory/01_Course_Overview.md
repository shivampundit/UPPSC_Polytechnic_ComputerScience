# Course Overview: Database Management Systems (DBMS)

## 1. Objective
Provide a practical-yet-rigorous foundation in database systems so that you can design schemas, write efficient queries, ensure data integrity, build transactional applications, and reason about modern alternatives (NoSQL, object, distributed systems) used in real products.

## 2. Coverage
- Core models: Relational, ER/EER, Calculus, SQL, Normalization
- Internals: Storage, buffer management, indexing, transactions, recovery
- Concurrency: Schedules, 2PL, deadlocks, MVCC, timestamp ordering
- Design: FDs, keys, BCNF/3NF/4NF/5NF, lossless decomposition, dependency preservation
- Practice: Query tuning, indexing strategies, cost reasoning, schema refactoring
- Beyond relational: NoSQL (KV, document, column, graph), CAP/BASE
- Interfaces: JDBC/ODBC, ORM, REST/GraphQL backends, web-app patterns
- Case studies: MySQL/MariaDB, PostgreSQL, Oracle, SQL Server, MongoDB, Cassandra, Neo4j

## 3. Introduction
Why DBMS instead of files? Because modern apps require strong guarantees (consistency, concurrency, crash recovery), declarative querying, and scalable access. DBMSs encode decades of research to provide these guarantees efficiently, letting developers focus on logic rather than re-implementing storage and synchronization.

Analogy: A city library versus a pile of loose books. A DBMS is the library—cataloged, searchable, multi-user, audited, and recoverable after disasters. Files are loose stacks—ok for single-user notes, risky for multi-user apps.

## 4. Theory (Bird’s‑eye view)
### 4.1 Data models and languages
- ER/EER modeling → conceptual design and constraints
- Relational model → tables, keys, constraints, integrity rules
- Algebra and Calculus → theoretical foundations for query processing and correctness
- SQL → practical DDL/DML/DQL/DCL/TCL with views, indexes, and transactions

### 4.2 Internals overview
- Storage: files, pages, extents, record formats, clustering
- Indexing: B+ Trees, Hash indexes, composite and covering indexes
- Buffer manager: caching, replacement policies, dirty pages, checkpoints
- Transactions: ACID properties, logging (WAL), ARIES recovery

### 4.3 Concurrency control
- Serializability theory, schedules, conflict/ view serializability
- Two-Phase Locking (basic/strict/rigorous), deadlocks and prevention
- Timestamp ordering, optimistic CC, multiversion (MVCC)

### 4.4 Design theory
- Functional dependencies, attribute closures, minimal covers
- Normal forms (1NF→BCNF/4NF/5NF), decomposition properties
- Practical trade-offs: normalization vs performance, denormalization for analytics

### 4.5 Beyond relational
- NoSQL types: Key-Value, Document, Column-family, Graph
- CAP theorem, BASE, event sourcing, eventual consistency patterns

## 5. Definitions & Key Terms
- Database: Organized collection of related data with minimal redundancy
- DBMS: Software suite to define, store, query, and protect data
- Schema vs Instance: Structure definition vs current data snapshot
- DDL/DML/DQL/DCL/TCL: SQL language families for structure, data, querying, control
- Transaction: Atomic unit of work with ACID properties
- Serializability: Concurrent execution equivalent to some serial order
- FD (Functional Dependency): X→Y means X determines Y
- Normalization: Refining schema to reduce redundancy and anomalies
- MVCC: Keep multiple versions of rows to allow non-blocking reads

## 6. Visual Overview
```
Client (Browser/Mobile)
				│ HTTP/HTTPS
				▼
Web/App Server ──▶ Connection Pool ──▶ DBMS
																 │
																 ├─ Storage (Files/Pages/Extents)
																 ├─ Buffer Pool (Caching)
																 ├─ Indexes (B+ Tree/Hash)
																 ├─ Transaction Manager (ACID)
																 └─ Recovery (WAL/ARIES)
```

## 7. Examples
### 7.1 SQL (schema + query)
```sql
CREATE TABLE STUDENT (
	StudentID INT PRIMARY KEY,
	Name VARCHAR(100) NOT NULL,
	Dept VARCHAR(50),
	GPA DECIMAL(3,2) CHECK (GPA BETWEEN 0 AND 10)
);

CREATE TABLE ENROLLMENT (
	StudentID INT,
	CourseID VARCHAR(10),
	Semester VARCHAR(10),
	Grade CHAR(2),
	PRIMARY KEY (StudentID, CourseID, Semester),
	FOREIGN KEY (StudentID) REFERENCES STUDENT(StudentID)
);

-- Query: Top students in CS
SELECT Name, GPA
FROM STUDENT
WHERE Dept = 'CS' AND GPA >= 9.0
ORDER BY GPA DESC;
```

### 7.2 Python (psycopg2 / PostgreSQL)
```python
import psycopg2

conn = psycopg2.connect(dbname="university", user="app", password="secret")
with conn:
		with conn.cursor() as cur:
				cur.execute("SELECT name, gpa FROM student WHERE dept=%s AND gpa >= %s ORDER BY gpa DESC", ("CS", 9.0))
				for name, gpa in cur.fetchall():
						print(name, gpa)
```

### 7.3 Java (JDBC)
```java
try (Connection c = DriverManager.getConnection(url, user, pass)) {
	String sql = "SELECT name, gpa FROM student WHERE dept=? AND gpa>=? ORDER BY gpa DESC";
	try (PreparedStatement ps = c.prepareStatement(sql)) {
		ps.setString(1, "CS");
		ps.setBigDecimal(2, new BigDecimal("9.0"));
		try (ResultSet rs = ps.executeQuery()) {
			while (rs.next()) System.out.println(rs.getString(1)+" " + rs.getBigDecimal(2));
		}
	}
}
```

## 8. Practice
- Design an ER diagram for a library (Books, Authors, Copies, Loans, Members) with constraints
- Convert to relational schema and identify keys, FDs
- Normalize to BCNF and justify decomposition (lossless, dependency preservation)
- Write SQL for: most borrowed books in last 30 days; top members by borrow count
- Propose indexes for the above queries and reason about selectivity

## 9. Common Misconceptions
- “Denormalization always speeds up” → It can harm writes and integrity; benchmark first
- “MVCC means no locks” → MVCC reduces read locks but still uses locks for writes/metadata
- “3NF equals BCNF” → 3NF allows some anomalies; BCNF is stricter but may break preservation
- “Indexes always help” → Poor selectivity or wrong order can hurt; maintainability matters
- “Files are enough for small apps” → Even small apps benefit from transactions and constraints

## 10. Quick Revision
- DBMS advantage: integrity, concurrency, recovery, declarative queries
- Foundations: ER/EER → Relational → Algebra/Calculus → SQL/Normalization
- Internals: pages, indexes, buffer, WAL, ARIES
- Concurrency: 2PL, deadlocks, timestamps, MVCC
- Design: FDs, closure, minimal cover, BCNF/3NF, lossless/dependency preservation
- Practice: query tuning, index design, parameterization, least-privilege

## 11. Resources
- Silberschatz, Korth, Sudarshan — Database System Concepts
- Ramakrishnan, Gehrke — Database Management Systems
- PostgreSQL, MySQL, SQL Server, Oracle official docs
- CMU 15-445/645 Database Systems (open course materials)
