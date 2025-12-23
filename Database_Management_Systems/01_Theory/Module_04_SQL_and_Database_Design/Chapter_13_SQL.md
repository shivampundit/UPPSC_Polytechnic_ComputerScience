# Chapter 13: SQL (Structured Query Language)

## 1. Chapter Objective
To master SQL—the standard language for relational database management systems—covering Data Definition Language (DDL), Data Manipulation Language (DML), Data Query Language (DQL), transaction control, and advanced features like joins, subqueries, views, and window functions.

## 2. Syllabus Coverage
* **Topic:** SQL (Structured Query Language)
* **Module:** 04 (SQL and Database Design)
* **Key Areas:** DDL, DML, DQL, Joins, Subqueries, Aggregation, Views, Indexes, Transactions, Window Functions

## 3. Conceptual Introduction
SQL (Structured Query Language) is the universal language for managing relational databases. Originally developed at IBM in the 1970s, SQL has become the standard for database interaction, supported by all major database systems (MySQL, PostgreSQL, Oracle, SQL Server, SQLite).

* **The Big Picture:** SQL is to databases what English is to communication—a standard language that lets you define structure (DDL), manipulate data (DML), retrieve information (DQL), and control access (DCL). Understanding SQL is essential for anyone working with data-driven applications.

* **Real-World Analogy:** Think of SQL as a restaurant ordering system: DDL is like designing the menu structure (categories, items, prices); DML is like placing orders (insert), modifying them (update), or canceling (delete); DQL is like querying "what dishes are available?" or "show me all vegetarian options"; and DCL is like access control (who can order, who can modify menu).

## 4. Core Theory Explanation

### A. SQL Language Components

```
┌────────────────────────────────────────────────┐
│               SQL LANGUAGE                     │
├────────────────────────────────────────────────┤
│ DDL (Data Definition Language)                │
│   - CREATE, ALTER, DROP                        │
│   - Define schema structure                    │
├────────────────────────────────────────────────┤
│ DML (Data Manipulation Language)               │
│   - INSERT, UPDATE, DELETE                     │
│   - Modify data                                │
├────────────────────────────────────────────────┤
│ DQL (Data Query Language)                      │
│   - SELECT                                     │
│   - Retrieve data                              │
├────────────────────────────────────────────────┤
│ DCL (Data Control Language)                    │
│   - GRANT, REVOKE                              │
│   - Access control                             │
├────────────────────────────────────────────────┤
│ TCL (Transaction Control Language)             │
│   - COMMIT, ROLLBACK, SAVEPOINT               │
│   - Transaction management                     │
└────────────────────────────────────────────────┘
```

### B. Data Definition Language (DDL)

#### 1. CREATE TABLE

**Syntax:**
```sql
CREATE TABLE table_name (
    column1 datatype constraints,
    column2 datatype constraints,
    ...
    table_constraints
);
```

**Example 1: Simple Table**

```sql
CREATE TABLE STUDENT (
    StudentID INT,
    Name VARCHAR(100),
    Email VARCHAR(100),
    DOB DATE,
    GPA DECIMAL(3,2)
);
```

**Example 2: With Constraints**

```sql
CREATE TABLE STUDENT (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(100) NOT NULL,
    Email VARCHAR(100) UNIQUE,
    Phone VARCHAR(15),
    DOB DATE,
    GPA DECIMAL(3,2) CHECK (GPA >= 0.0 AND GPA <= 4.0),
    Major VARCHAR(50) DEFAULT 'Undeclared',
    EnrollmentDate DATE DEFAULT CURRENT_DATE
);
```

**Column-Level Constraints:**

| Constraint | Description | Example |
| :--- | :--- | :--- |
| **PRIMARY KEY** | Unique identifier, NOT NULL | `StudentID INT PRIMARY KEY` |
| **FOREIGN KEY** | Reference to another table | `DeptID INT REFERENCES DEPARTMENT(DeptID)` |
| **NOT NULL** | Cannot be NULL | `Name VARCHAR(100) NOT NULL` |
| **UNIQUE** | No duplicates allowed | `Email VARCHAR(100) UNIQUE` |
| **CHECK** | Custom validation | `GPA DECIMAL(3,2) CHECK (GPA <= 4.0)` |
| **DEFAULT** | Default value if not provided | `Status VARCHAR(20) DEFAULT 'Active'` |
| **AUTO_INCREMENT** | Auto-generate values | `ID INT AUTO_INCREMENT` (MySQL) |

**Example 3: Table-Level Constraints**

```sql
CREATE TABLE ENROLLMENT (
    StudentID INT,
    CourseID VARCHAR(10),
    Semester VARCHAR(20),
    Grade CHAR(2),
    EnrollDate DATE,
    
    -- Table-level constraints
    PRIMARY KEY (StudentID, CourseID, Semester),
    FOREIGN KEY (StudentID) REFERENCES STUDENT(StudentID) 
        ON DELETE CASCADE 
        ON UPDATE CASCADE,
    FOREIGN KEY (CourseID) REFERENCES COURSE(CourseID)
        ON DELETE RESTRICT
        ON UPDATE CASCADE,
    CHECK (Grade IN ('A', 'A-', 'B+', 'B', 'B-', 'C+', 'C', 'D', 'F'))
);
```

**Referential Integrity Actions:**

| Action | Description |
| :--- | :--- |
| **CASCADE** | Propagate change to child rows |
| **RESTRICT** | Prevent if child rows exist |
| **SET NULL** | Set child FK to NULL |
| **SET DEFAULT** | Set child FK to default value |
| **NO ACTION** | Similar to RESTRICT |

**Example 4: Composite Primary Key**

```sql
CREATE TABLE COURSE_PREREQUISITE (
    CourseID VARCHAR(10),
    PrerequisiteID VARCHAR(10),
    PRIMARY KEY (CourseID, PrerequisiteID),
    FOREIGN KEY (CourseID) REFERENCES COURSE(CourseID),
    FOREIGN KEY (PrerequisiteID) REFERENCES COURSE(CourseID)
);
```

#### 2. Data Types

**Numeric Types:**

```sql
-- Integer types
TINYINT       -- 1 byte (-128 to 127)
SMALLINT      -- 2 bytes (-32,768 to 32,767)
INT/INTEGER   -- 4 bytes (-2B to 2B)
BIGINT        -- 8 bytes (very large)

-- Decimal types
DECIMAL(p,s)  -- Fixed precision (p digits, s after decimal)
NUMERIC(p,s)  -- Same as DECIMAL
FLOAT(p)      -- Floating point
REAL          -- Single precision float
DOUBLE        -- Double precision float

-- Examples
Price DECIMAL(10,2)  -- 12345678.90
Percentage DECIMAL(5,2)  -- 100.00
```

**String Types:**

```sql
CHAR(n)       -- Fixed length (padded with spaces)
VARCHAR(n)    -- Variable length (up to n chars)
TEXT          -- Large text (up to 65,535 chars)
MEDIUMTEXT    -- Up to 16MB
LONGTEXT      -- Up to 4GB

-- Examples
CountryCode CHAR(2)        -- 'US', 'IN'
Name VARCHAR(100)
Description TEXT
```

**Date/Time Types:**

```sql
DATE          -- YYYY-MM-DD (1000-01-01 to 9999-12-31)
TIME          -- HH:MM:SS
DATETIME      -- YYYY-MM-DD HH:MM:SS
TIMESTAMP     -- Unix timestamp with timezone
YEAR          -- YYYY

-- Examples
DOB DATE
AppointmentTime DATETIME
CreatedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP
```

**Other Types:**

```sql
BOOLEAN/BOOL  -- TRUE/FALSE (stored as TINYINT: 0/1)
BLOB          -- Binary Large Object
JSON          -- JSON data (MySQL 5.7+)
ENUM('val1','val2')  -- Enumeration
```

#### 3. ALTER TABLE

**Add Column:**
```sql
ALTER TABLE STUDENT 
ADD COLUMN Address VARCHAR(200);

ALTER TABLE STUDENT 
ADD COLUMN Country CHAR(2) DEFAULT 'US';
```

**Modify Column:**
```sql
ALTER TABLE STUDENT 
MODIFY COLUMN Name VARCHAR(150);  -- MySQL

ALTER TABLE STUDENT 
ALTER COLUMN Name TYPE VARCHAR(150);  -- PostgreSQL
```

**Rename Column:**
```sql
ALTER TABLE STUDENT 
RENAME COLUMN DOB TO DateOfBirth;  -- PostgreSQL/MySQL 8.0+

ALTER TABLE STUDENT 
CHANGE DOB DateOfBirth DATE;  -- MySQL
```

**Drop Column:**
```sql
ALTER TABLE STUDENT 
DROP COLUMN Address;
```

**Add Constraint:**
```sql
ALTER TABLE STUDENT 
ADD CONSTRAINT chk_gpa CHECK (GPA >= 0.0 AND GPA <= 4.0);

ALTER TABLE ENROLLMENT
ADD CONSTRAINT fk_student 
FOREIGN KEY (StudentID) REFERENCES STUDENT(StudentID);
```

**Drop Constraint:**
```sql
ALTER TABLE STUDENT 
DROP CONSTRAINT chk_gpa;

ALTER TABLE ENROLLMENT
DROP FOREIGN KEY fk_student;  -- MySQL
```

#### 4. DROP and TRUNCATE

**DROP TABLE:**
```sql
DROP TABLE IF EXISTS STUDENT;  -- Delete table and data
```

**TRUNCATE TABLE:**
```sql
TRUNCATE TABLE ENROLLMENT;  -- Delete all rows, keep structure
-- Faster than DELETE (no logging of individual rows)
-- Resets AUTO_INCREMENT
```

**Difference:**

```
┌─────────────┬────────────────┬────────────────────┐
│ Command     │ Structure      │ Data               │
├─────────────┼────────────────┼────────────────────┤
│ DROP        │ Removed        │ Removed            │
│ TRUNCATE    │ Kept           │ Removed (fast)     │
│ DELETE      │ Kept           │ Can remove some    │
└─────────────┴────────────────┴────────────────────┘
```

#### 5. CREATE INDEX

**Purpose:** Speed up query performance by creating indexes.

**Syntax:**
```sql
CREATE INDEX index_name ON table_name (column1, column2, ...);
CREATE UNIQUE INDEX index_name ON table_name (column);
```

**Examples:**

```sql
-- Single column index
CREATE INDEX idx_student_name ON STUDENT(Name);

-- Multi-column (composite) index
CREATE INDEX idx_student_major_gpa ON STUDENT(Major, GPA);

-- Unique index
CREATE UNIQUE INDEX idx_student_email ON STUDENT(Email);

-- Covering index (includes extra columns)
CREATE INDEX idx_enrollment_cover 
ON ENROLLMENT(StudentID, CourseID) INCLUDE (Grade, Semester);
```

**Index Considerations:**

```
✅ Use Indexes When:
- Columns frequently in WHERE clauses
- Columns used in JOIN conditions
- Columns in ORDER BY/GROUP BY
- High selectivity (many unique values)

❌ Avoid Indexes When:
- Small tables (full scan is faster)
- Frequently updated columns (index maintenance cost)
- Low selectivity (few unique values, e.g., Gender)
- Columns not used in queries
```

**DROP INDEX:**
```sql
DROP INDEX idx_student_name ON STUDENT;  -- MySQL
DROP INDEX idx_student_name;             -- PostgreSQL
```

#### 6. CREATE VIEW

**Definition:** A virtual table based on a SELECT query.

**Syntax:**
```sql
CREATE VIEW view_name AS
SELECT columns
FROM tables
WHERE conditions;
```

**Example 1: Simple View**

```sql
CREATE VIEW CS_STUDENTS AS
SELECT StudentID, Name, Email, GPA
FROM STUDENT
WHERE Major = 'CS';

-- Usage
SELECT * FROM CS_STUDENTS WHERE GPA > 3.5;
```

**Example 2: Complex View with Joins**

```sql
CREATE VIEW STUDENT_ENROLLMENTS AS
SELECT 
    S.StudentID,
    S.Name AS StudentName,
    C.CourseID,
    C.CourseName,
    E.Grade,
    E.Semester
FROM STUDENT S
JOIN ENROLLMENT E ON S.StudentID = E.StudentID
JOIN COURSE C ON E.CourseID = C.CourseID;

-- Usage
SELECT * FROM STUDENT_ENROLLMENTS 
WHERE StudentName = 'Alice';
```

**Example 3: Aggregate View**

```sql
CREATE VIEW DEPARTMENT_STATISTICS AS
SELECT 
    Major,
    COUNT(*) AS StudentCount,
    AVG(GPA) AS AverageGPA,
    MAX(GPA) AS HighestGPA,
    MIN(GPA) AS LowestGPA
FROM STUDENT
GROUP BY Major;

-- Usage
SELECT * FROM DEPARTMENT_STATISTICS 
ORDER BY AverageGPA DESC;
```

**Updatable Views:**

Views can be updatable if they meet certain conditions:

```
✅ Updatable View Conditions:
- No DISTINCT, GROUP BY, HAVING, UNION
- No aggregate functions (SUM, AVG, etc.)
- No subqueries in SELECT
- Based on single table or simple joins

❌ Non-Updatable:
- With aggregate functions
- With DISTINCT
- With GROUP BY
- Complex joins
```

**Example: Updatable View**

```sql
CREATE VIEW ACTIVE_STUDENTS AS
SELECT StudentID, Name, Email, Major
FROM STUDENT
WHERE Status = 'Active';

-- Can update through view
UPDATE ACTIVE_STUDENTS SET Email = 'new@email.com' WHERE StudentID = 1001;

-- Can insert through view
INSERT INTO ACTIVE_STUDENTS VALUES (1010, 'John', 'john@email.com', 'CS');
```

**WITH CHECK OPTION:**

```sql
CREATE VIEW HIGH_GPA_STUDENTS AS
SELECT * FROM STUDENT WHERE GPA >= 3.5
WITH CHECK OPTION;

-- This will fail (GPA < 3.5 violates view condition)
INSERT INTO HIGH_GPA_STUDENTS VALUES (1020, 'Jane', 'jane@email.com', 3.0);
```

**DROP VIEW:**
```sql
DROP VIEW IF EXISTS CS_STUDENTS;
```

### C. Data Manipulation Language (DML)

#### 1. INSERT

**Syntax:**
```sql
INSERT INTO table_name (column1, column2, ...)
VALUES (value1, value2, ...);
```

**Example 1: Insert Single Row**

```sql
INSERT INTO STUDENT (StudentID, Name, Email, Major, GPA)
VALUES (1001, 'Alice', 'alice@university.edu', 'CS', 3.8);
```

**Example 2: Insert Multiple Rows**

```sql
INSERT INTO STUDENT (StudentID, Name, Email, Major, GPA)
VALUES 
    (1002, 'Bob', 'bob@university.edu', 'EE', 3.5),
    (1003, 'Carol', 'carol@university.edu', 'CS', 3.9),
    (1004, 'Dave', 'dave@university.edu', 'MATH', 3.6);
```

**Example 3: Insert with Default Values**

```sql
-- Relies on DEFAULT constraints
INSERT INTO STUDENT (StudentID, Name, Email)
VALUES (1005, 'Eve', 'eve@university.edu');
-- Major will be 'Undeclared' (DEFAULT)
-- EnrollmentDate will be CURRENT_DATE (DEFAULT)
```

**Example 4: Insert from SELECT**

```sql
-- Create backup of high-GPA students
INSERT INTO HONOR_STUDENTS (StudentID, Name, GPA)
SELECT StudentID, Name, GPA
FROM STUDENT
WHERE GPA >= 3.8;
```

**Example 5: Insert with AUTO_INCREMENT**

```sql
-- StudentID is AUTO_INCREMENT
INSERT INTO STUDENT (Name, Email, Major, GPA)
VALUES ('Frank', 'frank@university.edu', 'CS', 3.7);
-- StudentID will be auto-generated
```

#### 2. UPDATE

**Syntax:**
```sql
UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition;
```

**⚠️ WARNING:** Always use WHERE clause to avoid updating all rows!

**Example 1: Update Single Row**

```sql
UPDATE STUDENT
SET GPA = 3.9
WHERE StudentID = 1001;
```

**Example 2: Update Multiple Columns**

```sql
UPDATE STUDENT
SET Email = 'alice.new@university.edu',
    Major = 'Computer Science'
WHERE StudentID = 1001;
```

**Example 3: Update Multiple Rows**

```sql
-- Give all CS students a 0.1 GPA boost
UPDATE STUDENT
SET GPA = GPA + 0.1
WHERE Major = 'CS' AND GPA < 4.0;
```

**Example 4: Update with Subquery**

```sql
-- Set Major to the most common major
UPDATE STUDENT
SET Major = (
    SELECT Major
    FROM STUDENT
    GROUP BY Major
    ORDER BY COUNT(*) DESC
    LIMIT 1
)
WHERE Major IS NULL;
```

**Example 5: Update from JOIN (MySQL)**

```sql
UPDATE ENROLLMENT E
JOIN COURSE C ON E.CourseID = C.CourseID
SET E.Credits = C.Credits
WHERE E.Credits IS NULL;
```

#### 3. DELETE

**Syntax:**
```sql
DELETE FROM table_name
WHERE condition;
```

**⚠️ WARNING:** Without WHERE, deletes ALL rows!

**Example 1: Delete Single Row**

```sql
DELETE FROM STUDENT
WHERE StudentID = 1001;
```

**Example 2: Delete Multiple Rows**

```sql
-- Delete students with GPA < 2.0
DELETE FROM STUDENT
WHERE GPA < 2.0;
```

**Example 3: Delete with Subquery**

```sql
-- Delete students with no enrollments
DELETE FROM STUDENT
WHERE StudentID NOT IN (SELECT DISTINCT StudentID FROM ENROLLMENT);
```

**Example 4: Delete All Rows (Keep Structure)**

```sql
DELETE FROM ENROLLMENT;  -- Slower, logs each deletion
-- OR
TRUNCATE TABLE ENROLLMENT;  -- Faster, no individual logging
```

#### 4. MERGE (UPSERT)

**MySQL (INSERT ... ON DUPLICATE KEY UPDATE):**

```sql
INSERT INTO STUDENT (StudentID, Name, Email, GPA)
VALUES (1001, 'Alice', 'alice@university.edu', 3.9)
ON DUPLICATE KEY UPDATE
    Name = VALUES(Name),
    Email = VALUES(Email),
    GPA = VALUES(GPA);
-- Updates if StudentID=1001 exists, inserts otherwise
```

**PostgreSQL (INSERT ... ON CONFLICT):**

```sql
INSERT INTO STUDENT (StudentID, Name, Email, GPA)
VALUES (1001, 'Alice', 'alice@university.edu', 3.9)
ON CONFLICT (StudentID) DO UPDATE
SET Name = EXCLUDED.Name,
    Email = EXCLUDED.Email,
    GPA = EXCLUDED.GPA;
```

**SQL Server (MERGE):**

```sql
MERGE INTO STUDENT AS target
USING (SELECT 1001 AS StudentID, 'Alice' AS Name, 
              'alice@university.edu' AS Email, 3.9 AS GPA) AS source
ON target.StudentID = source.StudentID
WHEN MATCHED THEN
    UPDATE SET Name = source.Name, Email = source.Email, GPA = source.GPA
WHEN NOT MATCHED THEN
    INSERT (StudentID, Name, Email, GPA)
    VALUES (source.StudentID, source.Name, source.Email, source.GPA);
```

### D. Data Query Language (DQL) - SELECT

#### 1. Basic SELECT

**Syntax:**
```sql
SELECT column1, column2, ...
FROM table_name
WHERE condition
ORDER BY column ASC/DESC
LIMIT n;
```

**Example 1: Select All Columns**

```sql
SELECT * FROM STUDENT;
```

**Example 2: Select Specific Columns**

```sql
SELECT Name, Major, GPA FROM STUDENT;
```

**Example 3: Select with WHERE**

```sql
SELECT Name, GPA 
FROM STUDENT 
WHERE Major = 'CS' AND GPA > 3.5;
```

**Example 4: Select with ORDER BY**

```sql
SELECT Name, GPA 
FROM STUDENT 
ORDER BY GPA DESC, Name ASC;
```

**Example 5: Select with LIMIT**

```sql
-- Top 10 students by GPA
SELECT Name, GPA 
FROM STUDENT 
ORDER BY GPA DESC 
LIMIT 10;

-- Pagination (skip 20, take 10)
SELECT Name, GPA 
FROM STUDENT 
ORDER BY Name
LIMIT 10 OFFSET 20;
```

#### 2. WHERE Clause Operators

**Comparison Operators:**

```sql
=     -- Equal
!=, <> -- Not equal
<     -- Less than
>     -- Greater than
<=    -- Less than or equal
>=    -- Greater than or equal

-- Examples
SELECT * FROM STUDENT WHERE GPA = 4.0;
SELECT * FROM STUDENT WHERE GPA != 4.0;
SELECT * FROM STUDENT WHERE GPA > 3.5;
```

**Logical Operators:**

```sql
AND   -- Both conditions must be true
OR    -- At least one condition must be true
NOT   -- Negation

-- Examples
SELECT * FROM STUDENT WHERE Major = 'CS' AND GPA > 3.5;
SELECT * FROM STUDENT WHERE Major = 'CS' OR Major = 'EE';
SELECT * FROM STUDENT WHERE NOT (GPA < 2.0);
```

**IN Operator:**

```sql
SELECT * FROM STUDENT 
WHERE Major IN ('CS', 'EE', 'MATH');
-- Equivalent to: Major='CS' OR Major='EE' OR Major='MATH'
```

**BETWEEN Operator:**

```sql
SELECT * FROM STUDENT 
WHERE GPA BETWEEN 3.0 AND 3.5;
-- Equivalent to: GPA >= 3.0 AND GPA <= 3.5
```

**LIKE Operator (Pattern Matching):**

```sql
-- % matches any sequence of characters
-- _ matches any single character

SELECT * FROM STUDENT WHERE Name LIKE 'A%';     -- Starts with 'A'
SELECT * FROM STUDENT WHERE Name LIKE '%son';   -- Ends with 'son'
SELECT * FROM STUDENT WHERE Name LIKE '%li%';   -- Contains 'li'
SELECT * FROM STUDENT WHERE Name LIKE 'J_hn';   -- John, Jahn
```

**IS NULL / IS NOT NULL:**

```sql
SELECT * FROM STUDENT WHERE Email IS NULL;
SELECT * FROM STUDENT WHERE Email IS NOT NULL;

-- Wrong: WHERE Email = NULL (doesn't work!)
```

#### 3. DISTINCT

**Remove Duplicates:**

```sql
SELECT DISTINCT Major FROM STUDENT;

-- Multiple columns (unique combinations)
SELECT DISTINCT Major, Year FROM STUDENT;
```

#### 4. Aggregate Functions

**Functions:**

| Function | Description | Example |
| :--- | :--- | :--- |
| **COUNT()** | Count rows | `COUNT(*)`, `COUNT(StudentID)` |
| **SUM()** | Sum values | `SUM(Credits)` |
| **AVG()** | Average value | `AVG(GPA)` |
| **MIN()** | Minimum value | `MIN(GPA)` |
| **MAX()** | Maximum value | `MAX(GPA)` |

**Examples:**

```sql
-- Count all students
SELECT COUNT(*) AS TotalStudents FROM STUDENT;

-- Count CS students
SELECT COUNT(*) AS CSStudents FROM STUDENT WHERE Major = 'CS';

-- Average GPA
SELECT AVG(GPA) AS AverageGPA FROM STUDENT;

-- Highest and lowest GPA
SELECT MAX(GPA) AS Highest, MIN(GPA) AS Lowest FROM STUDENT;

-- Total credits enrolled
SELECT SUM(C.Credits) AS TotalCredits
FROM ENROLLMENT E
JOIN COURSE C ON E.CourseID = C.CourseID
WHERE E.StudentID = 1001;
```

**COUNT(*) vs COUNT(column):**

```sql
SELECT COUNT(*) FROM STUDENT;         -- Counts all rows (including NULLs)
SELECT COUNT(Email) FROM STUDENT;     -- Counts non-NULL emails only
SELECT COUNT(DISTINCT Major) FROM STUDENT;  -- Counts unique majors
```

#### 5. GROUP BY and HAVING

**GROUP BY:** Group rows with same values.

**Syntax:**
```sql
SELECT column, aggregate_function(column)
FROM table
GROUP BY column
HAVING condition;
```

**Example 1: Count Students per Major**

```sql
SELECT Major, COUNT(*) AS StudentCount
FROM STUDENT
GROUP BY Major;

Output:
┌──────────┬──────────────┐
│  Major   │ StudentCount │
├──────────┼──────────────┤
│    CS    │      15      │
│    EE    │      10      │
│   MATH   │       8      │
└──────────┴──────────────┘
```

**Example 2: Average GPA per Major**

```sql
SELECT Major, AVG(GPA) AS AvgGPA, COUNT(*) AS Students
FROM STUDENT
GROUP BY Major
ORDER BY AvgGPA DESC;
```

**Example 3: HAVING Clause (Filter Groups)**

```sql
-- Majors with more than 10 students
SELECT Major, COUNT(*) AS StudentCount
FROM STUDENT
GROUP BY Major
HAVING COUNT(*) > 10;

-- WHERE filters rows, HAVING filters groups
```

**WHERE vs HAVING:**

```
┌──────────┬─────────────────────────┬──────────────────────┐
│ Clause   │ Filters                 │ When Applied         │
├──────────┼─────────────────────────┼──────────────────────┤
│ WHERE    │ Individual rows         │ Before grouping      │
│ HAVING   │ Groups (after agg)      │ After grouping       │
└──────────┴─────────────────────────┴──────────────────────┘
```

**Example 4: WHERE and HAVING Together**

```sql
-- Average GPA of CS students per year, only years with avg > 3.5
SELECT Year, AVG(GPA) AS AvgGPA
FROM STUDENT
WHERE Major = 'CS'           -- Filter rows first
GROUP BY Year
HAVING AVG(GPA) > 3.5        -- Filter groups after
ORDER BY Year;
```

#### 6. JOIN Operations

**Types of Joins:**

```
         R          S
      ┌────┐    ┌────┐
      │ 1  │    │ 2  │
      │ 2  │    │ 3  │
      │ 3  │    │ 4  │
      └────┘    └────┘

INNER JOIN: {2, 3} (only matching)
LEFT JOIN:  {1, 2, 3} (all from R)
RIGHT JOIN: {2, 3, 4} (all from S)
FULL JOIN:  {1, 2, 3, 4} (all from both)
```

**A. INNER JOIN**

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2 ON table1.column = table2.column;
```

**Example:**

```sql
-- Students with their enrollments
SELECT S.Name, E.CourseID, E.Grade
FROM STUDENT S
INNER JOIN ENROLLMENT E ON S.StudentID = E.StudentID;

-- Only students with enrollments appear
```

**B. LEFT (OUTER) JOIN**

**Syntax:**
```sql
SELECT columns
FROM table1
LEFT JOIN table2 ON table1.column = table2.column;
```

**Example:**

```sql
-- All students, with enrollments if any
SELECT S.Name, E.CourseID, E.Grade
FROM STUDENT S
LEFT JOIN ENROLLMENT E ON S.StudentID = E.StudentID;

-- Students without enrollments show NULL for CourseID and Grade
```

**C. RIGHT (OUTER) JOIN**

**Syntax:**
```sql
SELECT columns
FROM table1
RIGHT JOIN table2 ON table1.column = table2.column;
```

**Example:**

```sql
-- All enrollments, with student info if available
SELECT S.Name, E.CourseID, E.Grade
FROM STUDENT S
RIGHT JOIN ENROLLMENT E ON S.StudentID = E.StudentID;
```

**D. FULL (OUTER) JOIN**

**Syntax:**
```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2 ON table1.column = table2.column;
```

**Example:**

```sql
-- All students and all enrollments
SELECT S.Name, E.CourseID
FROM STUDENT S
FULL OUTER JOIN ENROLLMENT E ON S.StudentID = E.StudentID;
-- MySQL doesn't support FULL JOIN; use UNION of LEFT and RIGHT
```

**E. CROSS JOIN (Cartesian Product)**

```sql
-- All combinations
SELECT S.Name, C.CourseName
FROM STUDENT S
CROSS JOIN COURSE C;
-- Produces |STUDENT| × |COURSE| rows
```

**F. SELF JOIN**

```sql
-- Find pairs of students with same major
SELECT S1.Name AS Student1, S2.Name AS Student2, S1.Major
FROM STUDENT S1
JOIN STUDENT S2 ON S1.Major = S2.Major AND S1.StudentID < S2.StudentID;
```

**G. Multiple Joins**

```sql
-- Students with their courses and grades
SELECT 
    S.Name AS StudentName,
    C.CourseName,
    E.Grade,
    D.DeptName
FROM STUDENT S
JOIN ENROLLMENT E ON S.StudentID = E.StudentID
JOIN COURSE C ON E.CourseID = C.CourseID
JOIN DEPARTMENT D ON S.Major = D.DeptCode;
```

#### 7. Subqueries

**Definition:** A query nested inside another query.

**Types:**
- Scalar subquery (returns single value)
- Row subquery (returns single row)
- Table subquery (returns multiple rows)

**A. Subquery in WHERE with IN**

```sql
-- Students enrolled in CS courses
SELECT Name
FROM STUDENT
WHERE StudentID IN (
    SELECT StudentID
    FROM ENROLLMENT E
    JOIN COURSE C ON E.CourseID = C.CourseID
    WHERE C.Dept = 'CS'
);
```

**B. Subquery with EXISTS**

```sql
-- Students who have enrolled in at least one course
SELECT Name
FROM STUDENT S
WHERE EXISTS (
    SELECT 1
    FROM ENROLLMENT E
    WHERE E.StudentID = S.StudentID
);

-- NOT EXISTS for opposite
SELECT Name
FROM STUDENT S
WHERE NOT EXISTS (
    SELECT 1
    FROM ENROLLMENT E
    WHERE E.StudentID = S.StudentID
);
```

**C. Subquery with ALL/ANY**

```sql
-- Students with GPA higher than ALL EE students
SELECT Name, GPA
FROM STUDENT
WHERE GPA > ALL (
    SELECT GPA
    FROM STUDENT
    WHERE Major = 'EE'
);

-- Students with GPA higher than ANY EE student
SELECT Name, GPA
FROM STUDENT
WHERE GPA > ANY (
    SELECT GPA
    FROM STUDENT
    WHERE Major = 'EE'
);
```

**D. Scalar Subquery**

```sql
-- Students with above-average GPA
SELECT Name, GPA
FROM STUDENT
WHERE GPA > (SELECT AVG(GPA) FROM STUDENT);
```

**E. Subquery in FROM (Derived Table)**

```sql
-- Average GPA per major, showing only majors with avg > 3.5
SELECT Major, AvgGPA
FROM (
    SELECT Major, AVG(GPA) AS AvgGPA
    FROM STUDENT
    GROUP BY Major
) AS MajorStats
WHERE AvgGPA > 3.5;
```

**F. Correlated Subquery**

```sql
-- Students with GPA above their major's average
SELECT S1.Name, S1.GPA, S1.Major
FROM STUDENT S1
WHERE S1.GPA > (
    SELECT AVG(S2.GPA)
    FROM STUDENT S2
    WHERE S2.Major = S1.Major
);
```

#### 8. Common Table Expressions (CTEs)

**Syntax:**
```sql
WITH cte_name AS (
    SELECT ...
)
SELECT ... FROM cte_name;
```

**Example 1: Simple CTE**

```sql
WITH CS_Students AS (
    SELECT StudentID, Name, GPA
    FROM STUDENT
    WHERE Major = 'CS'
)
SELECT * FROM CS_Students WHERE GPA > 3.5;
```

**Example 2: Multiple CTEs**

```sql
WITH 
CS_Students AS (
    SELECT StudentID, Name, GPA FROM STUDENT WHERE Major = 'CS'
),
CS_Courses AS (
    SELECT CourseID, CourseName FROM COURSE WHERE Dept = 'CS'
)
SELECT S.Name, C.CourseName, E.Grade
FROM CS_Students S
JOIN ENROLLMENT E ON S.StudentID = E.StudentID
JOIN CS_Courses C ON E.CourseID = C.CourseID;
```

**Example 3: Recursive CTE (Hierarchy)**

```sql
-- Employee hierarchy (reporting structure)
WITH RECURSIVE EmployeeHierarchy AS (
    -- Base case: top-level employees
    SELECT EmployeeID, Name, ManagerID, 1 AS Level
    FROM EMPLOYEE
    WHERE ManagerID IS NULL
    
    UNION ALL
    
    -- Recursive case: employees reporting to previous level
    SELECT E.EmployeeID, E.Name, E.ManagerID, EH.Level + 1
    FROM EMPLOYEE E
    JOIN EmployeeHierarchy EH ON E.ManagerID = EH.EmployeeID
)
SELECT * FROM EmployeeHierarchy ORDER BY Level, Name;
```

#### 9. Window Functions

**Definition:** Perform calculations across rows related to current row.

**Syntax:**
```sql
function_name() OVER (
    PARTITION BY column
    ORDER BY column
    ROWS/RANGE frame_specification
)
```

**A. ROW_NUMBER()**

```sql
-- Rank students by GPA within each major
SELECT 
    Name,
    Major,
    GPA,
    ROW_NUMBER() OVER (PARTITION BY Major ORDER BY GPA DESC) AS Rank
FROM STUDENT;

Output:
┌────────┬────────┬─────┬──────┐
│  Name  │ Major  │ GPA │ Rank │
├────────┼────────┼─────┼──────┤
│ Carol  │  CS    │ 3.9 │  1   │
│ Alice  │  CS    │ 3.8 │  2   │
│ Eve    │  CS    │ 3.7 │  3   │
│ Bob    │  EE    │ 3.5 │  1   │
│ ...    │ ...    │ ... │ ...  │
└────────┴────────┴─────┴──────┘
```

**B. RANK() and DENSE_RANK()**

```sql
SELECT 
    Name,
    GPA,
    RANK() OVER (ORDER BY GPA DESC) AS Rank,
    DENSE_RANK() OVER (ORDER BY GPA DESC) AS DenseRank
FROM STUDENT;

-- RANK: 1, 2, 2, 4 (skips 3)
-- DENSE_RANK: 1, 2, 2, 3 (no skip)
```

**C. NTILE()**

```sql
-- Divide students into 4 quartiles by GPA
SELECT 
    Name,
    GPA,
    NTILE(4) OVER (ORDER BY GPA DESC) AS Quartile
FROM STUDENT;
```

**D. LAG() and LEAD()**

```sql
-- Compare each student's GPA with previous and next
SELECT 
    Name,
    GPA,
    LAG(GPA) OVER (ORDER BY GPA) AS PreviousGPA,
    LEAD(GPA) OVER (ORDER BY GPA) AS NextGPA
FROM STUDENT;
```

**E. Aggregate Window Functions**

```sql
-- Running total of credits
SELECT 
    StudentID,
    CourseID,
    Credits,
    SUM(Credits) OVER (
        PARTITION BY StudentID 
        ORDER BY EnrollDate
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS RunningTotal
FROM ENROLLMENT;

-- Moving average (last 3 courses)
SELECT 
    StudentID,
    CourseID,
    Grade,
    AVG(GradePoint) OVER (
        PARTITION BY StudentID 
        ORDER BY EnrollDate
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) AS MovingAvg
FROM ENROLLMENT;
```

**Frame Specifications:**

```sql
ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW  -- All rows up to current
ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING          -- Window of 3 rows
ROWS BETWEEN CURRENT ROW AND UNBOUNDED FOLLOWING  -- Current to end
```

### E. Transaction Control (TCL)

**Definition:** Manage transactions (units of work that must complete entirely or not at all).

#### 1. START TRANSACTION / BEGIN

```sql
START TRANSACTION;  -- MySQL, PostgreSQL
BEGIN TRANSACTION;  -- SQL Server
BEGIN;              -- PostgreSQL short form
```

#### 2. COMMIT

```sql
-- Save all changes permanently
START TRANSACTION;
UPDATE ACCOUNT SET Balance = Balance - 100 WHERE AccountID = 123;
UPDATE ACCOUNT SET Balance = Balance + 100 WHERE AccountID = 456;
COMMIT;  -- Both updates saved
```

#### 3. ROLLBACK

```sql
-- Undo all changes since START TRANSACTION
START TRANSACTION;
DELETE FROM STUDENT WHERE StudentID = 1001;
-- Oops, wrong student!
ROLLBACK;  -- Delete undone, student still exists
```

#### 4. SAVEPOINT

```sql
START TRANSACTION;
INSERT INTO STUDENT VALUES (1010, 'John', 'CS', 3.5);
SAVEPOINT sp1;

INSERT INTO STUDENT VALUES (1011, 'Jane', 'EE', 3.6);
SAVEPOINT sp2;

INSERT INTO STUDENT VALUES (1012, 'Jack', 'MATH', 3.7);

-- Oops, Jack's insert was wrong
ROLLBACK TO sp2;  -- Only Jack's insert undone
COMMIT;           -- John and Jane saved
```

#### 5. Transaction Isolation Levels

**SET TRANSACTION ISOLATION LEVEL:**

```sql
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

**Isolation Levels:**

```
┌─────────────────────┬─────────────┬──────────────┬──────────────┐
│ Level               │ Dirty Read  │ Non-Repeat   │ Phantom Read │
├─────────────────────┼─────────────┼──────────────┼──────────────┤
│ READ UNCOMMITTED    │ Possible    │ Possible     │ Possible     │
│ READ COMMITTED      │ Not Possible│ Possible     │ Possible     │
│ REPEATABLE READ     │ Not Possible│ Not Possible │ Possible     │
│ SERIALIZABLE        │ Not Possible│ Not Possible │ Not Possible │
└─────────────────────┴─────────────┴──────────────┴──────────────┘
```

**Example:**

```sql
-- Transaction 1
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
START TRANSACTION;
SELECT * FROM ACCOUNT WHERE AccountID = 123;
-- ... perform operations ...
COMMIT;
```

## 5. Definitions & Key Terminology

| Term | Definition |
| :--- | :--- |
| **DDL** | Data Definition Language (CREATE, ALTER, DROP) |
| **DML** | Data Manipulation Language (INSERT, UPDATE, DELETE) |
| **DQL** | Data Query Language (SELECT) |
| **DCL** | Data Control Language (GRANT, REVOKE) |
| **TCL** | Transaction Control Language (COMMIT, ROLLBACK) |
| **Primary Key** | Unique identifier for table rows |
| **Foreign Key** | Reference to primary key in another table |
| **Index** | Data structure to speed up queries |
| **View** | Virtual table based on SELECT query |
| **Transaction** | Unit of work (all or nothing) |
| **COMMIT** | Save transaction changes permanently |
| **ROLLBACK** | Undo transaction changes |
| **JOIN** | Combine rows from multiple tables |
| **Subquery** | Query nested inside another query |
| **CTE** | Common Table Expression (WITH clause) |
| **Window Function** | Calculate across row set related to current row |
| **Aggregate Function** | Compute single result from multiple rows |

## 6. Visual Learning 🎨

### 📊 SQL Command Categories

```
SQL COMMANDS
│
├── DDL (Data Definition)
│   ├── CREATE (table, index, view)
│   ├── ALTER (modify structure)
│   └── DROP (delete structure)
│
├── DML (Data Manipulation)
│   ├── INSERT (add rows)
│   ├── UPDATE (modify rows)
│   └── DELETE (remove rows)
│
├── DQL (Data Query)
│   └── SELECT (retrieve data)
│
├── DCL (Data Control)
│   ├── GRANT (give permissions)
│   └── REVOKE (remove permissions)
│
└── TCL (Transaction Control)
    ├── COMMIT (save changes)
    ├── ROLLBACK (undo changes)
    └── SAVEPOINT (partial rollback)
```

### 📊 Table 1: JOIN Types

| JOIN Type | Returns | Use Case |
| :--- | :--- | :--- |
| **INNER** | Only matching rows | Default, most common |
| **LEFT OUTER** | All from left + matching right | Keep all from left table |
| **RIGHT OUTER** | All from right + matching left | Keep all from right table |
| **FULL OUTER** | All from both | Keep all from both tables |
| **CROSS** | All combinations (Cartesian) | Generate all pairs |

### 📊 Table 2: Aggregate Functions

| Function | Purpose | NULL Handling |
| :--- | :--- | :--- |
| **COUNT(*)** | Count all rows | Counts NULL rows |
| **COUNT(col)** | Count non-NULL values | Ignores NULLs |
| **SUM(col)** | Sum values | Ignores NULLs |
| **AVG(col)** | Average value | Ignores NULLs |
| **MIN(col)** | Minimum value | Ignores NULLs |
| **MAX(col)** | Maximum value | Ignores NULLs |

### 📊 Table 3: WHERE vs HAVING

| Aspect | WHERE | HAVING |
| :--- | :--- | :--- |
| **Filters** | Individual rows | Groups (after aggregation) |
| **Applied** | Before GROUP BY | After GROUP BY |
| **Can Use** | Column names | Aggregate functions |
| **Example** | `WHERE GPA > 3.5` | `HAVING AVG(GPA) > 3.5` |

## 7. Solved Examples

### Example 1: Complex JOIN Query

**Problem:** Find students who enrolled in courses taught by Prof. Smith, along with grades.

**Solution:**

```sql
SELECT 
    S.Name AS StudentName,
    C.CourseName,
    E.Grade,
    P.Name AS ProfessorName
FROM STUDENT S
JOIN ENROLLMENT E ON S.StudentID = E.StudentID
JOIN COURSE C ON E.CourseID = C.CourseID
JOIN TEACHES T ON C.CourseID = T.CourseID
JOIN PROFESSOR P ON T.ProfessorID = P.ProfessorID
WHERE P.Name = 'Smith'
ORDER BY S.Name, C.CourseName;
```

---

### Example 2: Subquery with EXISTS

**Problem:** Find students who have never enrolled in any course.

**Solution:**

```sql
SELECT StudentID, Name, Major
FROM STUDENT S
WHERE NOT EXISTS (
    SELECT 1
    FROM ENROLLMENT E
    WHERE E.StudentID = S.StudentID
);
```

---

### Example 3: GROUP BY with HAVING

**Problem:** Find majors with more than 10 students and average GPA > 3.5.

**Solution:**

```sql
SELECT 
    Major,
    COUNT(*) AS StudentCount,
    AVG(GPA) AS AverageGPA
FROM STUDENT
GROUP BY Major
HAVING COUNT(*) > 10 AND AVG(GPA) > 3.5
ORDER BY AverageGPA DESC;
```

---

### Example 4: Window Function Ranking

**Problem:** Rank students within each major by GPA, showing top 3 per major.

**Solution:**

```sql
WITH RankedStudents AS (
    SELECT 
        Name,
        Major,
        GPA,
        ROW_NUMBER() OVER (PARTITION BY Major ORDER BY GPA DESC) AS Rank
    FROM STUDENT
)
SELECT Name, Major, GPA, Rank
FROM RankedStudents
WHERE Rank <= 3;
```

---

### Example 5: Correlated Subquery

**Problem:** Find students whose GPA is above their major's average.

**Solution:**

```sql
SELECT S1.Name, S1.Major, S1.GPA
FROM STUDENT S1
WHERE S1.GPA > (
    SELECT AVG(S2.GPA)
    FROM STUDENT S2
    WHERE S2.Major = S1.Major
);
```

---

### Example 6: LEFT JOIN to Find Missing Data

**Problem:** Find all students and show which ones have no enrollments.

**Solution:**

```sql
SELECT 
    S.StudentID,
    S.Name,
    COUNT(E.CourseID) AS CourseCount
FROM STUDENT S
LEFT JOIN ENROLLMENT E ON S.StudentID = E.StudentID
GROUP BY S.StudentID, S.Name
HAVING COUNT(E.CourseID) = 0;
```

---

### Example 7: CTE for Readability

**Problem:** Find the percentage of students in each major relative to total.

**Solution:**

```sql
WITH TotalCount AS (
    SELECT COUNT(*) AS Total FROM STUDENT
),
MajorCounts AS (
    SELECT Major, COUNT(*) AS Count
    FROM STUDENT
    GROUP BY Major
)
SELECT 
    M.Major,
    M.Count,
    ROUND(M.Count * 100.0 / T.Total, 2) AS Percentage
FROM MajorCounts M, TotalCount T
ORDER BY Percentage DESC;
```

---

### Example 8: CASE Statement

**Problem:** Categorize students by GPA: Excellent (>= 3.8), Good (3.5-3.8), Average (< 3.5).

**Solution:**

```sql
SELECT 
    Name,
    GPA,
    CASE
        WHEN GPA >= 3.8 THEN 'Excellent'
        WHEN GPA >= 3.5 THEN 'Good'
        ELSE 'Average'
    END AS Category
FROM STUDENT
ORDER BY GPA DESC;
```

## 8. Practice Questions

### Basic Level

1. Write a query to select all students with GPA > 3.5.
2. Create a table DEPARTMENT with columns: DeptID, DeptName, Building.
3. Insert 3 rows into the DEPARTMENT table.
4. Update the Building for DeptID = 1 to 'Engineering Hall'.
5. Delete all students with GPA < 2.0.
6. Write a query to count the number of students in each major.
7. Find the average GPA of all students.
8. List all distinct majors in the STUDENT table.
9. Write a query to find students whose names start with 'A'.
10. Select top 10 students by GPA.

### Intermediate Level

11. Join STUDENT and ENROLLMENT to show student names with their course IDs.
12. Find students who have not enrolled in any course (using LEFT JOIN).
13. Write a query to find majors with average GPA > 3.5.
14. Find courses that no student has enrolled in.
15. Create a view showing CS students with GPA > 3.7.
16. Use a subquery to find students with above-average GPA.
17. Find students enrolled in both CS101 and CS201.
18. Write a query using EXISTS to find students with at least one enrollment.
19. Find the second-highest GPA in each major.
20. Create an index on STUDENT(Major, GPA).

### Advanced Level

21. Use window functions to calculate running total of credits per student.
22. Write a recursive CTE to represent a course prerequisite hierarchy.
23. Find students who have taken all CS courses (division-like query).
24. Use CASE to assign letter grades based on GPA: A (>=3.7), B (3.0-3.7), C (<3.0).
25. Write a transaction to transfer credits between students with proper error handling.

## 9. Common Misconceptions

### ❌ Misconception 1: "SELECT * is always fine"
**✅ Reality:** SELECT * is inefficient. Always specify needed columns to reduce data transfer and improve performance.

### ❌ Misconception 2: "Indexes always improve performance"
**✅ Reality:** Indexes speed up SELECT but slow down INSERT/UPDATE/DELETE. Over-indexing can hurt performance.

### ❌ Misconception 3: "NULL = NULL returns TRUE"
**✅ Reality:** NULL is unknown. Use `IS NULL` and `IS NOT NULL`, not `= NULL`.

### ❌ Misconception 4: "DELETE and TRUNCATE are the same"
**✅ Reality:** DELETE is logged (can rollback), TRUNCATE is fast (no row-by-row logging, can't rollback).

### ❌ Misconception 5: "GROUP BY and DISTINCT are identical"
**✅ Reality:** DISTINCT removes duplicate rows; GROUP BY groups rows for aggregation. GROUP BY can do more.

### ❌ Misconception 6: "Subqueries are always slower than JOINs"
**✅ Reality:** Modern optimizers often convert subqueries to joins. Write readable code; optimizer handles performance.

### ❌ Misconception 7: "Views store data"
**✅ Reality:** Views are virtual tables (stored queries). They don't store data (except materialized views).

## 10. Quick Revision Notes

### SQL Command Summary

**DDL:**
- `CREATE TABLE` - Define table
- `ALTER TABLE` - Modify structure
- `DROP TABLE` - Delete table
- `CREATE INDEX` - Add index
- `CREATE VIEW` - Define view

**DML:**
- `INSERT INTO` - Add rows
- `UPDATE SET` - Modify rows
- `DELETE FROM` - Remove rows

**DQL:**
- `SELECT` - Query data
- `WHERE` - Filter rows
- `GROUP BY` - Group for aggregation
- `HAVING` - Filter groups
- `ORDER BY` - Sort results
- `LIMIT` - Restrict count

**TCL:**
- `START TRANSACTION` - Begin transaction
- `COMMIT` - Save changes
- `ROLLBACK` - Undo changes
- `SAVEPOINT` - Intermediate checkpoint

### Query Execution Order

```
SQL Written Order:
SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY

Actual Execution Order:
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
```

### JOIN Quick Reference

- **INNER JOIN**: Only matches
- **LEFT JOIN**: All from left + matches
- **RIGHT JOIN**: All from right + matches
- **FULL JOIN**: All from both
- **CROSS JOIN**: All combinations

### Window Function Template

```sql
FUNCTION() OVER (
    PARTITION BY column  -- Group rows
    ORDER BY column      -- Order within group
    ROWS/RANGE spec      -- Frame specification
)
```

## 11. Further Reading

1. **Advanced SQL Topics:**
   - Stored Procedures and Functions
   - Triggers
   - Cursors
   - Dynamic SQL

2. **Performance Optimization:**
   - Query execution plans (EXPLAIN)
   - Index strategies
   - Query rewriting
   - Caching

3. **Database-Specific Features:**
   - MySQL vs PostgreSQL vs SQL Server differences
   - JSON support in SQL
   - Full-text search
   - Spatial data (GIS)

4. **SQL Standards:**
   - SQL-92, SQL:1999, SQL:2003, SQL:2011, SQL:2016
   - Vendor extensions vs standard SQL

---

**End of Chapter 13**
