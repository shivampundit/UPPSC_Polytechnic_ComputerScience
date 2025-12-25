# MCQs: DDL, DML, and Database Interfaces

## Level 1 — Basic
1) CREATE TABLE is part of:
	A. DML  B. DDL  C. DCL  D. TCL
	Answer: B
	Explanation: DDL defines database structures like tables, indexes, schemas.

2) INSERT statement belongs to:
	A. DDL  B. DML  C. DQL  D. DCL
	Answer: B
	Explanation: DML manipulates data within defined structures.

3) ALTER TABLE is used to:
	A. Query data  B. Modify schema structure  C. Grant permissions  D. Commit transactions
	Answer: B
	Explanation: ALTER modifies existing table definitions (add/drop columns, constraints).

4) Primary key constraint is specified using:
	A. DML  B. DDL (CREATE/ALTER)  C. DCL  D. SELECT
	Answer: B
	Explanation: Constraints are part of table definition via DDL.

5) JDBC stands for:
	A. Java Database Connection  B. Java Database Connectivity  C. Java Data Broadcast  D. Java Design Code
	Answer: B
	Explanation: JDBC is Java API for connecting to relational databases.

## Level 2 — Intermediate
6) To add a NOT NULL constraint to existing column:
	A. INSERT  B. ALTER TABLE ... MODIFY/ALTER COLUMN  C. UPDATE  D. DROP TABLE
	Answer: B
	Explanation: ALTER TABLE changes column definitions including constraints.

7) ODBC provides:
	A. Java-only access  B. Language-independent database API  C. NoSQL only  D. File system
	Answer: B
	Explanation: ODBC offers standard interface for C/C++ and other languages.

8) Foreign key with ON DELETE CASCADE:
	A. Prevents delete  B. Automatically deletes child rows  C. No effect  D. Requires manual delete
	Answer: B
	Explanation: Cascading delete propagates parent deletion to referencing rows.

9) CHECK constraint enforces:
	A. Uniqueness  B. Row-level conditions  C. Foreign keys  D. Indexes
	Answer: B
	Explanation: CHECK validates per-row predicates (e.g., age >= 0).

10) TRUNCATE TABLE:
	A. Removes all rows quickly  B. Deletes one row  C. Drops table  D. Adds column
	Answer: A
	Explanation: TRUNCATE empties table faster than DELETE but cannot be rolled back in all DBMS.

## Level 3 — Advanced
11) Prepared statements in JDBC prevent:
	A. Connections  B. SQL injection via parameter binding  C. Transactions  D. Schema changes
	Answer: B
	Explanation: Parameters are safely escaped, preventing malicious SQL.

12) Connection pooling improves:
	A. Schema design  B. Performance by reusing connections  C. Query syntax  D. Physical storage
	Answer: B
	Explanation: Pool avoids overhead of creating/destroying connections repeatedly.

13) ResultSet in JDBC:
	A. Modifies schema  B. Represents query result rows  C. Grants permissions  D. Defines tables
	Answer: B
	Explanation: ResultSet iterates over SELECT query results.

14) CREATE INDEX improves:
	A. Data integrity  B. Query performance on indexed columns  C. Transaction isolation  D. Schema independence
	Answer: B
	Explanation: Indexes speed up searches and joins on specified attributes.

15) DROP TABLE with CASCADE:
	A. Only drops table if empty  B. Drops table and dependent objects (views, FKs)  C. No effect  D. Renames table
	Answer: B
	Explanation: CASCADE removes all dependent structures automatically.

16) UNIQUE constraint allows:
	A. Duplicates  B. Multiple NULLs (in most DBMS)  C. No NULLs  D. Foreign keys only
	Answer: B
	Explanation: UNIQUE prevents duplicate non-NULL values but typically allows multiple NULLs.

17) CallableStatement in JDBC is for:
	A. DDL only  B. Executing stored procedures  C. SELECT only  D. Schema evolution
	Answer: B
	Explanation: CallableStatement invokes stored procedures/functions with parameters.

18) Transaction isolation level is set via:
	A. DDL  B. Connection.setTransactionIsolation()  C. CREATE TABLE  D. INSERT
	Answer: B
	Explanation: Isolation level is connection property in JDBC/ODBC.

19) Batch updates in JDBC:
	A. One statement at a time  B. Execute multiple statements in single round-trip  C. No benefit  D. Only for SELECT
	Answer: B
	Explanation: Batching reduces network overhead for bulk operations.

20) CREATE VIEW defines:
	A. Physical table  B. Virtual table derived from query  C. Index  D. Transaction log
	Answer: B
	Explanation: View is stored query providing logical abstraction.

21) WITH CHECK OPTION on view:
	A. No effect  B. Prevents inserts/updates violating view condition  C. Drops view  D. Indexes view
	Answer: B
	Explanation: Enforces that modified rows remain visible through view.

22) ODBC driver manager:
	A. Executes queries  B. Routes calls to appropriate database driver  C. Stores data  D. Defines schema
	Answer: B
	Explanation: Manager provides abstraction layer between application and DBMS-specific drivers.

23) JDBC Type 4 driver:
	A. ODBC bridge  B. Pure Java, direct protocol to DBMS  C. Native library  D. Middleware
	Answer: B
	Explanation: Type 4 is pure Java, communicating directly with database using native protocol.

24) AUTO_INCREMENT (MySQL) or SERIAL (PostgreSQL):
	A. Foreign key  B. Auto-generates unique sequential values  C. Index type  D. Transaction mode
	Answer: B
	Explanation: Automatically assigns incrementing IDs for new rows.

25) Executing DDL auto-commits in some DBMS:
	A. Never  B. Yes, DDL often commits pending transactions  C. Only SELECT  D. No effect
	Answer: B
	Explanation: Many systems commit open transactions when DDL executes, ending current transaction.
