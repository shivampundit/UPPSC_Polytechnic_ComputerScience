# MCQs: SQL

## Level 1 — Basic
1) Which keyword removes duplicates?
	A. ALL  B. DISTINCT  C. UNIQUE  D. ONLY
	Answer: B
	Explanation: DISTINCT filters duplicate rows from the result set.

2) Which clause filters groups after aggregation?
	A. WHERE  B. HAVING  C. GROUP BY  D. QUALIFY
	Answer: B
	Explanation: HAVING applies conditions on aggregates, after GROUP BY.

3) Which join returns unmatched rows from left table too?
	A. INNER  B. LEFT OUTER  C. RIGHT OUTER  D. FULL OUTER
	Answer: B
	Explanation: LEFT OUTER includes left rows with NULLs for missing right.

4) To create an index:
	A. CREATE VIEW  B. CREATE INDEX  C. CREATE KEY  D. ALTER TABLE ONLY
	Answer: B
	Explanation: CREATE INDEX defines secondary access paths.

5) Default isolation in many systems is:
	A. READ UNCOMMITTED  B. READ COMMITTED  C. REPEATABLE READ  D. SERIALIZABLE
	Answer: B
	Explanation: PostgreSQL/Oracle use RC or equivalent consistent reads.

## Level 2 — Intermediate
6) Choose a primary key for ENROLLMENT(StudentID, CourseID, Semester, Grade):
	A. (StudentID)  B. (CourseID)  C. (StudentID, CourseID, Semester)  D. (Grade)
	Answer: C
	Explanation: Composite key uniquely identifies enrollment per term.

7) The query to count distinct students per dept:
```sql
SELECT dept, COUNT(DISTINCT studentid) FROM student GROUP BY dept;
```
	A. Correct  B. Incorrect (needs HAVING)  C. Incorrect (DISTINCT not allowed)  D. Incorrect (GROUP BY first)
	Answer: A
	Explanation: Aggregation by dept with distinct count is valid SQL.

8) A window function requires:
	A. GROUP BY  B. OVER()  C. HAVING  D. DISTINCT
	Answer: B
	Explanation: OVER defines partition/order for analytic functions.

9) Correlated subquery example:
```sql
SELECT s.name FROM student s
WHERE gpa > (SELECT AVG(gpa) FROM student WHERE dept = s.dept);
```
	A. Not correlated  B. Correlated  C. Invalid  D. Needs DISTINCT
	Answer: B
	Explanation: Inner query references outer `s.dept`.

10) To ensure FK deletes child rows automatically:
	A. ON UPDATE CASCADE  B. ON DELETE RESTRICT  C. ON DELETE CASCADE  D. NO ACTION
	Answer: C
	Explanation: Cascading delete propagates parent deletions.

## Level 3 — Advanced
11) Choose index for query:
```sql
SELECT * FROM orders WHERE customer_id=? AND created_at>=? ORDER BY created_at DESC LIMIT 20;
```
	A. INDEX(created_at)  B. INDEX(customer_id)  C. INDEX(customer_id, created_at)  D. INDEX(created_at, customer_id)
	Answer: C
	Explanation: Composite with leading customer_id supports filter and order.

12) A sargable predicate is:
	A. Function on column prevents index use  B. Column compared to constant or parameter  C. Always using LIKE '%x%'  D. Using casts on the column
	Answer: B
	Explanation: Sargable predicates allow index seeks.

13) Which is equivalent to NOT EXISTS?
	A. LEFT JOIN ... WHERE right.id IS NULL  B. CROSS JOIN  C. RIGHT JOIN ... IS NOT NULL  D. FULL OUTER JOIN
	Answer: A
	Explanation: Anti-join pattern filters rows without matches.

14) Window rank vs dense_rank:
	A. Both same  B. rank skips numbers on ties; dense_rank doesn't  C. dense_rank skips; rank doesn't  D. Neither supports ties
	Answer: B
	Explanation: rank: 1,1,3; dense_rank: 1,1,2.

15) Serializable anomalies prevented include:
	A. Dirty reads only  B. Non-repeatable only  C. Phantoms, write skew, all rw anomalies  D. None
	Answer: C
	Explanation: SERIALIZABLE forbids all anomalies by equivalence to serial order.

16) Upsert in PostgreSQL is:
	A. MERGE  B. INSERT ... ON CONFLICT DO UPDATE  C. REPLACE  D. UPDATE ... ON DUP
	Answer: B
	Explanation: `ON CONFLICT` provides standard upsert semantics.

17) SQL to get top-3 per dept:
```sql
SELECT * FROM (
	SELECT s.*, ROW_NUMBER() OVER (PARTITION BY dept ORDER BY gpa DESC) rn
	FROM student s
) t WHERE rn <= 3;
```
	A. Correct  B. Incorrect (use RANK)  C. Needs GROUP BY  D. Not portable
	Answer: A
	Explanation: Row_number with partition gives per-group ranking.

18) A covering index:
	A. Includes all columns needed by the query  B. Is clustered only  C. Prevents table scans always  D. Covers DDL
	Answer: A
	Explanation: Allows query to be answered from index alone.

19) Predicate to avoid sargability:
	A. col >= ? AND col < ?  B. DATE(col) = ?  C. col BETWEEN ? AND ?  D. col = ?
	Answer: B
	Explanation: Applying functions to indexed columns can prevent index seeks.

20) A materialized view helps when:
	A. Data never read  B. Expensive aggregations reused  C. OLTP only  D. Always
	Answer: B
	Explanation: Precomputed results speed up repeated heavy queries.

21) To ensure deterministic pagination, prefer:
	A. LIMIT/OFFSET alone  B. ORDER BY with stable keyset and WHERE > last_key  C. Random order  D. No order by
	Answer: B
	Explanation: Keyset pagination avoids drift and large offsets.

22) SQL injection is mitigated by:
	A. Escaping only  B. Prepared statements with parameters  C. Concatenation carefully  D. Disabling logs
	Answer: B
	Explanation: Parameterization prevents malicious token injection into SQL.

23) To find students in all core courses, use:
	A. GROUP BY ... COUNT DISTINCT = total  B. UNION ALL  C. CROSS JOIN  D. RIGHT JOIN
	Answer: A
	Explanation: Division pattern with counts.

24) To compute running total per dept:
```sql
SUM(gpa) OVER (PARTITION BY dept ORDER BY studentid ROWS UNBOUNDED PRECEDING)
```
	A. Valid window expression  B. Invalid  C. Needs GROUP BY  D. Requires materialized view
	Answer: A
	Explanation: Standard cumulative window aggregate.

25) A check constraint enforces:
	A. Cross-table condition  B. Row-level predicate  C. View-only rule  D. Nullability only
	Answer: B
	Explanation: CHECK validates per-row conditions.

26) A foreign key enforces:
A. Uniqueness B. Referential integrity C. Null checks D. Index requirement
Answer: B

27) SERIALIZABLE isolation prevents:
A. Dirty reads only B. Non-repeatable reads C. Phantoms as well D. None of the above
Answer: C

28)Window function example:
A. SUM() OVER (PARTITION BY dept) B. SUM() GROUP BY dept C. EXISTS D. CREATE VIEW
Answer: A

29) Updatable view requires:
A. Aggregations B. DISTINCT C. Single base table or simple joins D. UNION
Answer: C
