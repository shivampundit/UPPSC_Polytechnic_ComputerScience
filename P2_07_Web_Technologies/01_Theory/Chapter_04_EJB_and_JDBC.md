# Chapter 4: Enterprise Java — EJB and JDBC

## Enterprise JavaBeans (EJB)

EJB is a server-side component architecture for building distributed, transactional enterprise applications.

### EJB Architecture

```
Client                    EJB Container (App Server)
┌──────────┐          ┌─────────────────────────────┐
│  Client  │──RMI/──→│  EJB Container              │
│  (Web,   │  IIOP   │  ┌─────────────────────┐    │
│  Desktop)│          │  │   Enterprise Bean    │    │
│          │          │  │  ┌─────────────┐     │    │
│          │          │  │  │ Business    │     │    │
│          │          │  │  │ Logic       │     │    │
│          │          │  │  └─────────────┘     │    │
│          │          │  └─────────────────────┘    │
│          │          │                              │
│          │          │  Services: Transaction,      │
│          │          │  Security, Persistence,      │
│          │          │  Concurrency, Lifecycle      │
│          │          └─────────────────────────────┘
└──────────┘                      │
                           ┌──────↓───────┐
                           │   Database   │
                           └──────────────┘
```

### EJB Types

| Type | Description | Use |
|---|---|---|
| **Session Bean** | Business logic; created per client session | Business processing |
| — Stateless | No conversation state between calls | Scalable services |
| — Stateful | Maintains state across calls from same client | Shopping cart, wizard |
| — Singleton | One instance per application | Shared configuration |
| **Message-Driven Bean (MDB)** | Asynchronous JMS message processing | Event handling |

**Note:** Entity Beans (EJB 2.x) are replaced by **JPA** (Java Persistence API) in modern Java EE.

### Container Services

| Service | Description |
|---|---|
| **Transaction management** | Declarative or programmatic (CMT, BMT) |
| **Security** | Role-based access control |
| **Persistence** | JPA for ORM |
| **Concurrency** | Container manages thread safety |
| **Lifecycle management** | Create, pool, destroy beans |
| **Naming/Directory** | JNDI lookup for beans and resources |

---

## JDBC (Java Database Connectivity)

JDBC provides Java applications a standard API to connect to and operate on relational databases.

### JDBC Architecture

```
Java Application
      │
  ┌───↓────────────┐
  │  JDBC API       │  (java.sql.*, javax.sql.*)
  ├────────────────┤
  │  JDBC Driver    │  (Type 1–4)
  │  Manager        │
  ├────────────────┤
  │  JDBC Driver    │  (vendor-specific: MySQL, Oracle, PostgreSQL)
  └───────┬────────┘
          │
    ┌─────↓──────┐
    │  Database   │
    └────────────┘
```

### JDBC Driver Types

| Type | Name | Description | Performance |
|---|---|---|---|
| 1 | JDBC-ODBC Bridge | Uses ODBC driver | Slow (two bridges) |
| 2 | Native API | Partly Java, uses native DB library | Better |
| 3 | Network Protocol | Java → middleware → DB | Flexible |
| 4 | **Thin Driver** | Pure Java, direct to DB protocol | Best (standard) |

### JDBC Steps

```
1. Load driver
2. Establish connection
3. Create statement
4. Execute query
5. Process results
6. Close connection
```

### JDBC Code Example

```java
// 1. Load driver (optional in modern JDBC)
Class.forName("com.mysql.cj.jdbc.Driver");

// 2. Connect
Connection conn = DriverManager.getConnection(
    "jdbc:mysql://localhost:3306/mydb", "user", "pass");

// 3-4. Query
PreparedStatement pstmt = conn.prepareStatement(
    "SELECT name, age FROM students WHERE age > ?");
pstmt.setInt(1, 18);
ResultSet rs = pstmt.executeQuery();

// 5. Process results
while (rs.next()) {
    String name = rs.getString("name");
    int age = rs.getInt("age");
}

// 6. Close
rs.close();
pstmt.close();
conn.close();
```

### JDBC Statement Types

| Type | Description | Use |
|---|---|---|
| **Statement** | Static SQL | Simple queries (no parameters) |
| **PreparedStatement** | Precompiled SQL with parameters | Parameterized queries (**prevent SQL injection**) |
| **CallableStatement** | Call stored procedures | Database procedures/functions |

### Merging Data from Multiple Tables

SQL JOIN queries via JDBC:

```sql
-- Inner join
SELECT s.name, c.course_name, e.grade
FROM students s
JOIN enrollments e ON s.id = e.student_id
JOIN courses c ON e.course_id = c.id
WHERE e.grade > 'B';
```

| Join Type | Description |
|---|---|
| INNER JOIN | Only matching rows from both tables |
| LEFT JOIN | All rows from left + matching from right |
| RIGHT JOIN | All rows from right + matching from left |
| FULL OUTER JOIN | All rows from both tables |
| CROSS JOIN | Cartesian product |

### ResultSet Types

| Type | Scrolling | Sensitivity to Changes |
|---|---|---|
| TYPE_FORWARD_ONLY | Forward only | N/A |
| TYPE_SCROLL_INSENSITIVE | Both directions | Not sensitive to DB changes |
| TYPE_SCROLL_SENSITIVE | Both directions | Reflects DB changes |

### Transaction Management in JDBC

```java
conn.setAutoCommit(false);  // Start transaction
try {
    stmt.executeUpdate("UPDATE accounts SET balance = balance - 100 WHERE id = 1");
    stmt.executeUpdate("UPDATE accounts SET balance = balance + 100 WHERE id = 2");
    conn.commit();    // Both succeed → commit
} catch (SQLException e) {
    conn.rollback();  // Either fails → rollback
}
```

### Connection Pooling

Reuse database connections instead of creating new ones for each request.

| Feature | Without Pooling | With Pooling |
|---|---|---|
| Connection creation | Each request | Reused from pool |
| Performance | Slow (connect/disconnect overhead) | Fast |
| Resources | High (many open connections) | Controlled (pool size limit) |
| Libraries | — | HikariCP, Apache DBCP, C3P0 |
