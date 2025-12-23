# MCQs: Data Independence and Languages

## Level 1 — Basic
1) Physical data independence means:
	A. No physical storage  B. Changing storage without affecting logical schema  C. No indexes  D. Query independence
	Answer: B
	Explanation: Physical changes (files, indexes) don't require application modifications.

2) Logical data independence protects:
	A. Storage from queries  B. External views from conceptual changes  C. Transactions  D. Physical files
	Answer: B
	Explanation: Views insulate applications from logical schema evolution.

3) DDL stands for:
	A. Data Definition Language  B. Data Description Language  C. Database Definition Logic  D. Data Design Language
	Answer: A
	Explanation: DDL defines schema structures (CREATE, ALTER, DROP).

4) DML is used to:
	A. Define schema  B. Manipulate data (INSERT, UPDATE, DELETE)  C. Grant permissions  D. Backup database
	Answer: B
	Explanation: DML operates on data instances within defined schema.

5) DCL commands include:
	A. SELECT, INSERT  B. CREATE, DROP  C. GRANT, REVOKE  D. BEGIN, COMMIT
	Answer: C
	Explanation: DCL controls access permissions and security.

## Level 2 — Intermediate
6) View definition provides:
	A. Physical storage  B. Logical abstraction over base tables  C. Transaction log  D. Backup
	Answer: B
	Explanation: Views offer customized, restricted perspectives on data.

7) Changing index type (B-tree to hash) affects:
	A. Logical schema  B. External views  C. Only internal schema  D. All schemas
	Answer: C
	Explanation: Index is physical implementation detail, hidden from logical/external.

8) DQL refers to:
	A. Data Query Language (SELECT)  B. Data Quality Logic  C. Database Query Log  D. DDL subset
	Answer: A
	Explanation: DQL retrieves data without modifying it; SELECT is primary DQL.

9) TCL commands manage:
	A. Tables  B. Transactions (COMMIT, ROLLBACK)  C. Columns  D. Constraints
	Answer: B
	Explanation: TCL controls transaction boundaries and consistency.

10) Embedded SQL uses:
	A. Only DDL  B. SQL within host language (C, Java)  C. Stored procedures only  D. No SQL
	Answer: B
	Explanation: Precompilers translate embedded SQL into host language calls.

## Level 3 — Advanced
11) Achieving logical independence via views works when:
	A. Views are updatable  B. Views hide schema changes from applications  C. No joins  D. Physical only
	Answer: B
	Explanation: Views abstract conceptual changes; applications query views unchanged.

12) A non-updatable view typically contains:
	A. Single table  B. Aggregates or DISTINCT  C. Primary key only  D. No WHERE
	Answer: B
	Explanation: Aggregations make reverse mapping to base rows ambiguous.

13) Metadata catalog stores:
	A. User data  B. Schema definitions and statistics  C. Transaction log  D. Backup copies
	Answer: B
	Explanation: Catalog (data dictionary) holds schema info, constraints, permissions.

14) SQL is classified as:
	A. Procedural  B. Declarative  C. Assembly-like  D. Hardware language
	Answer: B
	Explanation: SQL specifies what to retrieve, not how (optimizer decides).

15) Impedance mismatch refers to:
	A. Hardware issue  B. Difference between relational and host language type systems  C. Network latency  D. Physical schema
	Answer: B
	Explanation: Set-oriented SQL vs record-oriented host language creates mapping challenges.

16) Stored procedures provide:
	A. Only data retrieval  B. Encapsulated logic executed on server  C. Client-side only  D. No reuse
	Answer: B
	Explanation: Procedures reduce network traffic, centralize logic, and enhance security.

17) Parameterized queries prevent:
	A. Data loss  B. SQL injection attacks  C. Index usage  D. View creation
	Answer: B
	Explanation: Bind parameters separate code from data, blocking injection.

18) Data sublanguage means SQL is:
	A. Standalone OS  B. Embedded within another language  C. Hardware control  D. Network protocol
	Answer: B
	Explanation: SQL is hosted in languages like Java, Python, C for application logic.

19) Cursor in embedded SQL allows:
	A. Bulk operations only  B. Row-by-row retrieval from result set  C. Schema changes  D. Index creation
	Answer: B
	Explanation: Cursors iterate over query results one tuple at a time.

20) PreparedStatement advantages include:
	A. No reuse  B. Performance (query plan cached) and security (parameterized)  C. Schema evolution  D. Physical independence
	Answer: B
	Explanation: Precompiled plans and safe parameter binding improve speed and safety.

21) SQLJ is:
	A. JavaScript SQL  B. Static SQL embedded in Java  C. NoSQL variant  D. XML database
	Answer: B
	Explanation: SQLJ offers compile-time checking for SQL in Java code.

22) ORM frameworks like Hibernate provide:
	A. Direct SQL only  B. Object-relational mapping, abstracting SQL  C. NoSQL access  D. Physical tuning
	Answer: B
	Explanation: ORM maps objects to tables, reducing impedance mismatch.

23) View materialization:
	A. Always real-time  B. Precomputes and stores view results  C. Never allowed  D. Only for DDL
	Answer: B
	Explanation: Materialized views cache expensive query results, refreshed periodically.

24) Query rewriting with views:
	A. Changes data  B. Transforms view queries into base table operations  C. Prevents SELECT  D. Only for UPDATE
	Answer: B
	Explanation: DBMS expands view definition into equivalent query on underlying tables.

25) Independence achieved by schema mapping:
	A. No mappings  B. External-conceptual and conceptual-internal mappings  C. Physical only  D. Query only
	Answer: B
	Explanation: Mappings translate between schema levels, enabling independence.
