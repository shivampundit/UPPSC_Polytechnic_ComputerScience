# Chapter 19: Web Interface to DBMS

## 1. Chapter Objective
Design and implement secure, performant web interfaces that connect applications to relational databases using drivers (JDBC/psycopg2), ORMs (Hibernate/SQLAlchemy), and RESTful patterns with correct handling of pooling, transactions, errors, and security.

## 2. Syllabus Coverage
- Web to DBMS architecture: client → server → DB
- HTTP statelessness and session management
- Database connectivity: JDBC/ODBC, drivers, connection strings
- Connection pooling and transactions
- Data access patterns: DAO/Repository, ORM vs SQL
- API design: REST endpoints, pagination, sorting, filtering
- Security: SQL injection prevention, authz/authn, least-privilege, secrets
- Performance: indexes, N+1 avoidance, caching

## 3. Conceptual Introduction
Web apps are stateless at the HTTP layer, while DBMS connections are stateful and scarce. The server bridges this gap by managing a pool of database connections, opening transactions per request when needed, and ensuring work completes or rolls back safely.

Analogy: Think of a call center (web server) with a limited number of phone lines (DB connections). Customers (clients) call in randomly. A dispatcher (pool) assigns an available line to each request and retrieves it after call completion. Policies ensure lines aren’t held idle and calls don’t eavesdrop on each other (isolation/security).

## 4. Core Theory Explanation

### A. Architecture and Flow
```
Client (Browser/Mobile)
		 │  HTTPS
		 ▼
Web/App Server (Controllers)
		 │  Data Access Layer
		 ▼
Connection Pool  ──▶  DB Driver (JDBC/psycopg2)
		 │                    │
		 └────────────────────┴──▶ DBMS (SQL)
```

Steps per request (typical):
1) Parse and validate input (query/path/body)
2) Authorize the caller (role/claims)
3) Acquire pooled connection
4) Start transaction (if needed)
5) Execute parameterized SQL or ORM query
6) Map results to DTO/JSON and return
7) Commit or rollback; release connection

### B. Connection Pooling
- Purpose: reduce overhead of frequent connect/disconnect; cap concurrent DB connections
- Examples: HikariCP (Java), PgBouncer (Postgres), SQLAlchemy pool (Python)
- Key parameters: max pool size, idle timeout, connection test query, leak detection

### C. Transactions
- Scope: per-request for multi-statement consistency; read-only transactions for pure reads
- Isolation: choose per endpoint (e.g., READ COMMITTED as default, SERIALIZABLE for critical)
- Pattern: begin → execute → commit/rollback → release

### D. ORM vs Hand-written SQL
- ORM benefits: abstraction, model validation, migrations, composable queries
- Hand SQL benefits: control, performance tuning, vendor features
- Guidance: mix-and-match; profile queries; log slow queries; avoid N+1 selects

### E. Pagination, Sorting, Filtering
- Pagination: `LIMIT/OFFSET` or keyset pagination for large datasets
- Sorting: whitelist sortable fields; validate direction (ASC/DESC)
- Filtering: build safe predicate sets, never concatenate raw input into SQL

### F. Security Essentials
- SQL injection prevention: always use prepared statements/parameter binding
- Least privilege: dedicated DB users per service; narrow GRANTs
- Secret management: environment variables, vaults; never hard-code credentials
- Output encoding: avoid JSON injection; set correct content-type
- Auditing: log authenticated user, IP, endpoint, query timing

## 5. Definitions & Key Terminology
- Data Access Object (DAO): Class encapsulating DB operations for an entity
- DTO (Data Transfer Object): Shape for data exchange with clients
- Connection Pool: Reusable set of DB connections managed by the server
- Prepared Statement: Precompiled SQL with bind parameters
- N+1 Problem: Many small queries triggered by iterating parent results without batching
- Keyset Pagination: Pagination via stable sort keys for consistent pages

## 6. Visual Learning
```
┌──────────────┐   HTTP   ┌──────────────┐    SQL     ┌───────────────┐
│   Browser    │ ───────▶ │   Web/API    │ ─────────▶ │     DBMS      │
│  (Client)    │         │  Server      │           │  (RDBMS)     │
└──────────────┘ ◀─────── │ (Controllers)│ ◀──────── │ (Queries)    │
													└──────────────┘           └───────────────┘
																	│
																	▼
													Connection Pool
																	│
												 Prepared Statements
```

## 7. Worked Examples

### 7.1 Python (Flask + psycopg2 + pooling)
```python
from flask import Flask, request, jsonify
import psycopg2
import psycopg2.pool
import os

app = Flask(__name__)

pool = psycopg2.pool.SimpleConnectionPool(
		minconn=1,
		maxconn=10,
		dsn=os.getenv("PG_DSN", "dbname=university user=app password=secret host=localhost")
)

@app.get("/students")
def list_students():
		dept = request.args.get("dept")
		min_gpa = request.args.get("min_gpa", type=float, default=0.0)
		limit = min(request.args.get("limit", type=int, default=50), 100)
		offset = request.args.get("offset", type=int, default=0)

		# Validate allowed sort fields/directions
		sort = request.args.get("sort", default="gpa")
		direction = request.args.get("dir", default="desc").lower()
		allowed_sorts = {"name", "gpa", "studentid"}
		if sort not in allowed_sorts: sort = "gpa"
		if direction not in {"asc", "desc"}: direction = "desc"

		conn = pool.getconn()
		try:
				with conn, conn.cursor() as cur:
						sql = f"""
								SELECT studentid, name, dept, gpa
								FROM student
								WHERE (%s IS NULL OR dept = %s) AND gpa >= %s
								ORDER BY {sort} {direction}
								LIMIT %s OFFSET %s
						"""
						cur.execute(sql, (dept, dept, min_gpa, limit, offset))
						rows = cur.fetchall()
						data = [{
								"studentId": r[0], "name": r[1], "dept": r[2], "gpa": float(r[3])
						} for r in rows]
						return jsonify(data)
		finally:
				pool.putconn(conn)

if __name__ == "__main__":
		app.run(debug=True)
```

### 7.2 Java (Spring Boot + JDBC + HikariCP)
```java
@RestController
@RequestMapping("/api")
public class StudentController {
	private final JdbcTemplate jdbc;
	public StudentController(JdbcTemplate jdbc) { this.jdbc = jdbc; }

	@GetMapping("/students")
	public List<StudentDto> list(
			@RequestParam(required=false) String dept,
			@RequestParam(defaultValue="0.0") double min_gpa,
			@RequestParam(defaultValue="50") int limit,
			@RequestParam(defaultValue="0") int offset) {
		limit = Math.min(limit, 100);
		String sql = """
			SELECT studentid, name, dept, gpa
			FROM student
			WHERE (? IS NULL OR dept = ?) AND gpa >= ?
			ORDER BY gpa DESC
			LIMIT ? OFFSET ?
		""";
		return jdbc.query(sql,
				(rs, i) -> new StudentDto(rs.getInt(1), rs.getString(2), rs.getString(3), rs.getBigDecimal(4)),
				dept, dept, min_gpa, limit, offset);
	}
}
```

### 7.3 SQL: Parameterization and roles
```sql
-- Application role with least privileges
CREATE ROLE app_user LOGIN PASSWORD 'strong-secret';
GRANT CONNECT ON DATABASE university TO app_user;
GRANT USAGE ON SCHEMA public TO app_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE student, enrollment TO app_user;

-- Parameterized query shape (placeholders vary by driver)
-- SELECT name FROM student WHERE dept = $1 AND gpa >= $2;
```

## 8. Practice Questions
- Level 1 (Basic)
	- Explain why connection pooling is needed in web apps
	- Show how prepared statements mitigate SQL injection
	- Identify where to place COMMIT/ROLLBACK in a request lifecycle
- Level 2 (Intermediate)
	- Implement keyset pagination for `/students` sorted by `studentid`
	- Add server-side sorting with whitelist and direction validation
	- Compare ORM vs SQL for a complex join; measure and reason about plans
- Level 3 (Advanced)
	- Design idempotent endpoints for payment callbacks with transactional outbox
	- Add caching for read-heavy endpoints (ETag, 304, Redis) and invalidation strategy
	- Implement per-tenant schema with role-based isolation and secure search predicates

## 9. Common Misconceptions
- “ORMs eliminate the need to learn SQL” → You still need SQL to reason about performance
- “LIMIT/OFFSET is always fine” → Large offsets can be slow; prefer keyset pagination
- “Using string concatenation is okay if I sanitize” → Use prepared statements exclusively
- “Bigger pools are faster” → Oversized pools cause thrashing; size based on DB resources
- “READ UNCOMMITTED is safe for reads” → Can see dirty data; prefer snapshot reads (MVCC)

## 10. Quick Revision
- HTTP is stateless; use a connection pool to the DBMS
- Always parameterize queries; least-privilege DB roles
- Choose ORM + SQL pragmatically; watch for N+1
- Transactions per request as needed; commit/rollback paths
- Use pagination, sorting, filtering with strict validation

## 11. Resources
- OWASP Cheat Sheet: SQL Injection Prevention, API Security
- HikariCP, PgBouncer, SQLAlchemy docs
- Spring Data JPA, Flask/FASTAPI best practices
- PostgreSQL, MySQL optimization guides
