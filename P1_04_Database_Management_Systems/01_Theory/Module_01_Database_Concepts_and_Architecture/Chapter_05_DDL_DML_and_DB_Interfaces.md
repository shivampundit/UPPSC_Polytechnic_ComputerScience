# Chapter 05: DDL, DML, and Database Interfaces

## 1. Chapter Objective
To gain comprehensive understanding of Data Definition Language (DDL) and Data Manipulation Language (DML) syntax and semantics, and to master various database interfaces including JDBC, ODBC, and ORM frameworks for application-database connectivity.

## 2. Syllabus Coverage
* **Topic:** DDL, DML, and Database Interfaces
* **Module:** 01 (Database Concepts and Architecture)

## 3. Conceptual Introduction
Database languages provide the means to define, manipulate, and interact with data. While DDL shapes the structure of our data container, DML fills and manages the contents. Database interfaces serve as bridges connecting applications to databases.

* **The Big Picture:** Think of DDL as the architect's blueprint language that defines rooms and structures, DML as the language movers use to arrange furniture, and database interfaces as the doors and hallways that let people access different rooms.
* **Real-World Analogy:** Building a library: DDL creates the shelving system and catalog structure, DML adds/removes/rearranges books, and interfaces (like library cards, online catalogs, mobile apps) provide different ways to access the same collection.

## 4. Core Theory Explanation

### A. Data Definition Language (DDL) - In Depth

#### 1. CREATE Statement - Building Database Objects

**A. Creating Databases**
```sql
-- Basic database creation
CREATE DATABASE UniversityDB;

-- With character set
CREATE DATABASE UniversityDB
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;

-- PostgreSQL with options
CREATE DATABASE UniversityDB
WITH OWNER = admin
ENCODING = 'UTF8'
LC_COLLATE = 'en_US.UTF-8'
LC_CTYPE = 'en_US.UTF-8'
TABLESPACE = pg_default;
```

**B. Creating Tables - Basic to Advanced**

**Simple Table:**
```sql
CREATE TABLE STUDENT (
    StudentID INT,
    FirstName VARCHAR(50),
    LastName VARCHAR(50),
    Email VARCHAR(100)
);
```

**Table with Constraints:**
```sql
CREATE TABLE STUDENT (
    StudentID INT PRIMARY KEY AUTO_INCREMENT,
    FirstName VARCHAR(50) NOT NULL,
    LastName VARCHAR(50) NOT NULL,
    Email VARCHAR(100) NOT NULL UNIQUE,
    DateOfBirth DATE,
    GPA DECIMAL(3,2) CHECK (GPA >= 0.0 AND GPA <= 4.0),
    DepartmentID INT,
    EnrollmentDate DATE DEFAULT CURRENT_DATE,
    Status VARCHAR(20) DEFAULT 'Active' 
        CHECK (Status IN ('Active', 'Graduated', 'Suspended', 'Withdrawn')),
    CONSTRAINT fk_dept FOREIGN KEY (DepartmentID) 
        REFERENCES DEPARTMENT(DeptID)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);
```

**Table with Multiple Constraints:**
```sql
CREATE TABLE ENROLLMENT (
    EnrollmentID INT AUTO_INCREMENT,
    StudentID INT NOT NULL,
    CourseID VARCHAR(10) NOT NULL,
    Semester VARCHAR(20) NOT NULL,
    Year INT NOT NULL,
    Grade CHAR(2) CHECK (Grade IN ('A', 'A-', 'B+', 'B', 'B-', 'C+', 'C', 'D', 'F')),
    EnrollDate DATE DEFAULT CURRENT_DATE,
    DropDate DATE,
    
    -- Primary Key
    PRIMARY KEY (EnrollmentID),
    
    -- Unique constraint on combination
    UNIQUE (StudentID, CourseID, Semester, Year),
    
    -- Foreign Keys
    CONSTRAINT fk_enrollment_student 
        FOREIGN KEY (StudentID) REFERENCES STUDENT(StudentID)
        ON DELETE CASCADE,
    
    CONSTRAINT fk_enrollment_course 
        FOREIGN KEY (CourseID) REFERENCES COURSE(CourseID)
        ON DELETE RESTRICT,
    
    -- Additional constraints
    CONSTRAINT chk_drop_after_enroll 
        CHECK (DropDate IS NULL OR DropDate >= EnrollDate),
        
    CONSTRAINT chk_valid_year 
        CHECK (Year >= 2000 AND Year <= 2100)
);
```

**Table with Advanced Features:**
```sql
CREATE TABLE EMPLOYEE (
    EmpID INT PRIMARY KEY,
    FirstName VARCHAR(50) NOT NULL,
    LastName VARCHAR(50) NOT NULL,
    FullName VARCHAR(101) GENERATED ALWAYS AS 
        (CONCAT(FirstName, ' ', LastName)) STORED,
    Email VARCHAR(100) UNIQUE,
    Phone VARCHAR(15),
    HireDate DATE NOT NULL DEFAULT CURRENT_DATE,
    Salary DECIMAL(10,2) CHECK (Salary > 0),
    ManagerID INT,
    DeptID INT,
    
    -- Self-referencing foreign key
    FOREIGN KEY (ManagerID) REFERENCES EMPLOYEE(EmpID)
        ON DELETE SET NULL,
    
    FOREIGN KEY (DeptID) REFERENCES DEPARTMENT(DeptID),
    
    -- Composite check
    CONSTRAINT chk_manager 
        CHECK (ManagerID IS NULL OR ManagerID <> EmpID)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

#### 2. Constraint Types - Complete Reference

**A. PRIMARY KEY**
```sql
-- Single column
CREATE TABLE PRODUCT (
    ProductID INT PRIMARY KEY,
    Name VARCHAR(100)
);

-- Composite primary key
CREATE TABLE ORDER_ITEM (
    OrderID INT,
    ProductID INT,
    Quantity INT,
    PRIMARY KEY (OrderID, ProductID)
);

-- Named primary key
CREATE TABLE CUSTOMER (
    CustomerID INT,
    Name VARCHAR(100),
    CONSTRAINT pk_customer PRIMARY KEY (CustomerID)
);
```

**B. FOREIGN KEY with Actions**
```sql
CREATE TABLE ORDER_DETAILS (
    OrderDetailID INT PRIMARY KEY,
    OrderID INT,
    ProductID INT,
    
    -- CASCADE: Delete/update propagates
    FOREIGN KEY (OrderID) REFERENCES ORDERS(OrderID)
        ON DELETE CASCADE
        ON UPDATE CASCADE,
    
    -- RESTRICT: Prevents delete/update if referenced
    FOREIGN KEY (ProductID) REFERENCES PRODUCTS(ProductID)
        ON DELETE RESTRICT
        ON UPDATE RESTRICT
);

-- Other options:
-- ON DELETE SET NULL: Sets foreign key to NULL
-- ON DELETE SET DEFAULT: Sets to default value
-- ON DELETE NO ACTION: Same as RESTRICT
```

**C. UNIQUE Constraint**
```sql
-- Single column
CREATE TABLE USER_ACCOUNT (
    UserID INT PRIMARY KEY,
    Username VARCHAR(50) UNIQUE,
    Email VARCHAR(100) UNIQUE
);

-- Composite unique
CREATE TABLE ROOM_BOOKING (
    BookingID INT PRIMARY KEY,
    RoomNumber VARCHAR(10),
    BookingDate DATE,
    TimeSlot VARCHAR(20),
    UNIQUE (RoomNumber, BookingDate, TimeSlot)
);
```

**D. CHECK Constraint**
```sql
CREATE TABLE PRODUCT (
    ProductID INT PRIMARY KEY,
    Name VARCHAR(100) NOT NULL,
    Price DECIMAL(10,2) CHECK (Price > 0),
    Stock INT CHECK (Stock >= 0),
    Category VARCHAR(50) CHECK (Category IN ('Electronics', 'Clothing', 'Books', 'Food')),
    DiscountPercent DECIMAL(5,2) CHECK (DiscountPercent BETWEEN 0 AND 100),
    
    -- Named check constraint
    CONSTRAINT chk_price_discount 
        CHECK (Price * (1 - DiscountPercent/100) >= 0)
);
```

**E. NOT NULL and DEFAULT**
```sql
CREATE TABLE LOG_ENTRY (
    LogID INT PRIMARY KEY AUTO_INCREMENT,
    UserID INT NOT NULL,
    Action VARCHAR(100) NOT NULL,
    Timestamp DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    IPAddress VARCHAR(45),
    Status VARCHAR(20) DEFAULT 'Success',
    ErrorMessage TEXT
);
```

#### 3. CREATE INDEX - Performance Optimization

**Index Types:**
```sql
-- Simple index
CREATE INDEX idx_employee_lastname ON EMPLOYEE(LastName);

-- Composite index (order matters!)
CREATE INDEX idx_employee_dept_sal ON EMPLOYEE(DepartmentID, Salary);

-- Unique index
CREATE UNIQUE INDEX idx_employee_email ON EMPLOYEE(Email);

-- Partial/Filtered index (PostgreSQL)
CREATE INDEX idx_active_employees ON EMPLOYEE(Status)
WHERE Status = 'Active';

-- Full-text index (MySQL)
CREATE FULLTEXT INDEX idx_product_description ON PRODUCT(Description);

-- Functional index (PostgreSQL)
CREATE INDEX idx_employee_lower_email ON EMPLOYEE(LOWER(Email));

-- Descending index
CREATE INDEX idx_employee_salary_desc ON EMPLOYEE(Salary DESC);
```

**Index Usage Example:**
```sql
-- Without index: Full table scan O(n)
SELECT * FROM EMPLOYEE WHERE LastName = 'Smith';

-- Create index
CREATE INDEX idx_employee_lastname ON EMPLOYEE(LastName);

-- With index: Index seek O(log n)
SELECT * FROM EMPLOYEE WHERE LastName = 'Smith';
```

#### 4. ALTER Statement - Modifying Structures

**Adding Columns:**
```sql
-- Add single column
ALTER TABLE EMPLOYEE
ADD Phone VARCHAR(15);

-- Add multiple columns
ALTER TABLE EMPLOYEE
ADD (
    Mobile VARCHAR(15),
    EmergencyContact VARCHAR(15),
    BloodGroup VARCHAR(5)
);

-- Add column with constraints
ALTER TABLE EMPLOYEE
ADD Email VARCHAR(100) UNIQUE NOT NULL DEFAULT 'noemail@company.com';

-- Add column with position (MySQL)
ALTER TABLE EMPLOYEE
ADD DateOfBirth DATE AFTER LastName;
```

**Modifying Columns:**
```sql
-- Change data type
ALTER TABLE EMPLOYEE
MODIFY Salary DECIMAL(12,2);

-- Change to NOT NULL
ALTER TABLE EMPLOYEE
MODIFY Email VARCHAR(100) NOT NULL;

-- Rename column (MySQL)
ALTER TABLE EMPLOYEE
CHANGE COLUMN Phone PhoneNumber VARCHAR(15);

-- Rename column (PostgreSQL)
ALTER TABLE EMPLOYEE
RENAME COLUMN Phone TO PhoneNumber;

-- Set default
ALTER TABLE EMPLOYEE
ALTER COLUMN Status SET DEFAULT 'Active';

-- Drop default
ALTER TABLE EMPLOYEE
ALTER COLUMN Status DROP DEFAULT;
```

**Dropping Columns:**
```sql
-- Drop single column
ALTER TABLE EMPLOYEE
DROP COLUMN Phone;

-- Drop multiple columns (some DBMS)
ALTER TABLE EMPLOYEE
DROP COLUMN Phone,
DROP COLUMN Fax;
```

**Adding/Dropping Constraints:**
```sql
-- Add primary key
ALTER TABLE EMPLOYEE
ADD PRIMARY KEY (EmpID);

-- Add foreign key
ALTER TABLE EMPLOYEE
ADD CONSTRAINT fk_emp_dept 
FOREIGN KEY (DepartmentID) REFERENCES DEPARTMENT(DeptID);

-- Add check constraint
ALTER TABLE EMPLOYEE
ADD CONSTRAINT chk_salary CHECK (Salary > 0);

-- Add unique constraint
ALTER TABLE EMPLOYEE
ADD CONSTRAINT uk_email UNIQUE (Email);

-- Drop constraint
ALTER TABLE EMPLOYEE
DROP CONSTRAINT chk_salary;

-- Drop primary key
ALTER TABLE EMPLOYEE
DROP PRIMARY KEY;

-- Drop foreign key
ALTER TABLE EMPLOYEE
DROP FOREIGN KEY fk_emp_dept;
```

**Renaming Tables:**
```sql
-- MySQL/PostgreSQL
ALTER TABLE EMPLOYEE RENAME TO STAFF;

-- SQL Server
EXEC sp_rename 'EMPLOYEE', 'STAFF';
```

#### 5. DROP and TRUNCATE

**DROP - Remove Objects:**
```sql
-- Drop table
DROP TABLE EMPLOYEE;

-- Drop if exists (prevents error)
DROP TABLE IF EXISTS EMPLOYEE;

-- Drop with CASCADE (removes dependent objects)
DROP TABLE DEPARTMENT CASCADE;

-- Drop index
DROP INDEX idx_employee_lastname ON EMPLOYEE;

-- Drop database
DROP DATABASE UniversityDB;
```

**TRUNCATE - Remove All Data:**
```sql
-- Truncate table (faster than DELETE, resets AUTO_INCREMENT)
TRUNCATE TABLE LOG_ENTRY;

-- Cannot be rolled back in most DBMS
-- Removes all rows but keeps structure
```

**DELETE vs TRUNCATE vs DROP:**
```
┌──────────────┬─────────────┬──────────────┬─────────────┐
│ Operation    │ DELETE      │ TRUNCATE     │ DROP        │
├──────────────┼─────────────┼──────────────┼─────────────┤
│ Type         │ DML         │ DDL          │ DDL         │
│ Rollback     │ Yes         │ No (usually) │ No          │
│ WHERE clause │ Yes         │ No           │ N/A         │
│ Speed        │ Slow        │ Fast         │ Fastest     │
│ Triggers     │ Fires       │ No           │ No          │
│ Structure    │ Keeps       │ Keeps        │ Removes     │
│ Identity     │ Keeps       │ Resets       │ Removes     │
│ Logging      │ Row-level   │ Minimal      │ Minimal     │
└──────────────┴─────────────┴──────────────┴─────────────┘
```

### B. Data Manipulation Language (DML) - In Depth

#### 1. INSERT - Adding Data

**Single Row Insert:**
```sql
-- With column names (recommended)
INSERT INTO STUDENT (StudentID, FirstName, LastName, Email, GPA)
VALUES (1001, 'Alice', 'Smith', 'alice@university.edu', 3.8);

-- Without column names (risky - depends on column order)
INSERT INTO STUDENT
VALUES (1002, 'Bob', 'Johnson', 'bob@university.edu', NULL, 3.5, 
        1, '2025-09-01', 'Active');
```

**Multiple Row Insert:**
```sql
INSERT INTO STUDENT (StudentID, FirstName, LastName, Email, GPA)
VALUES 
    (1003, 'Carol', 'Williams', 'carol@university.edu', 3.9),
    (1004, 'David', 'Brown', 'david@university.edu', 3.2),
    (1005, 'Eve', 'Davis', 'eve@university.edu', 3.6);
```

**INSERT from SELECT:**
```sql
-- Copy data from another table
INSERT INTO ARCHIVED_STUDENTS
SELECT * FROM STUDENT
WHERE GraduationDate < '2020-01-01';

-- Insert with transformation
INSERT INTO STUDENT_SUMMARY (StudentID, FullName, AvgGrade)
SELECT 
    S.StudentID,
    CONCAT(S.FirstName, ' ', S.LastName),
    AVG(E.NumericGrade)
FROM STUDENT S
JOIN ENROLLMENT E ON S.StudentID = E.StudentID
GROUP BY S.StudentID, S.FirstName, S.LastName;
```

**INSERT with DEFAULT and NULL:**
```sql
-- Using DEFAULT keyword
INSERT INTO LOG_ENTRY (UserID, Action)
VALUES (101, 'Login');
-- Timestamp uses DEFAULT CURRENT_TIMESTAMP

-- Explicit NULL
INSERT INTO STUDENT (StudentID, FirstName, LastName, Email, GPA)
VALUES (1006, 'Frank', 'Miller', 'frank@university.edu', NULL);
```

**INSERT ON DUPLICATE KEY (MySQL):**
```sql
INSERT INTO STUDENT (StudentID, FirstName, LastName, Email, GPA)
VALUES (1001, 'Alice', 'Smith-Updated', 'alice@university.edu', 3.9)
ON DUPLICATE KEY UPDATE
    LastName = VALUES(LastName),
    GPA = VALUES(GPA);
```

**UPSERT (PostgreSQL):**
```sql
INSERT INTO STUDENT (StudentID, FirstName, LastName, Email, GPA)
VALUES (1001, 'Alice', 'Smith', 'alice@university.edu', 3.9)
ON CONFLICT (StudentID) 
DO UPDATE SET
    LastName = EXCLUDED.LastName,
    GPA = EXCLUDED.GPA;
```

#### 2. SELECT - Querying Data (Comprehensive)

**Basic SELECT:**
```sql
-- All columns
SELECT * FROM STUDENT;

-- Specific columns
SELECT StudentID, FirstName, LastName, GPA FROM STUDENT;

-- With aliases
SELECT 
    StudentID AS ID,
    CONCAT(FirstName, ' ', LastName) AS FullName,
    GPA AS GradePointAverage
FROM STUDENT;

-- DISTINCT (remove duplicates)
SELECT DISTINCT DepartmentID FROM STUDENT;

-- LIMIT (MySQL/PostgreSQL)
SELECT * FROM STUDENT LIMIT 10;

-- TOP (SQL Server)
SELECT TOP 10 * FROM STUDENT;
```

**WHERE Clause - Filtering:**
```sql
-- Comparison operators
SELECT * FROM STUDENT WHERE GPA >= 3.5;
SELECT * FROM STUDENT WHERE DepartmentID = 1;
SELECT * FROM STUDENT WHERE FirstName != 'Alice';

-- Logical operators
SELECT * FROM STUDENT
WHERE GPA >= 3.5 AND DepartmentID = 1;

SELECT * FROM STUDENT
WHERE GPA >= 3.8 OR GPA IS NULL;

SELECT * FROM STUDENT
WHERE NOT (Status = 'Suspended');

-- BETWEEN
SELECT * FROM STUDENT
WHERE GPA BETWEEN 3.0 AND 4.0;

-- IN
SELECT * FROM STUDENT
WHERE DepartmentID IN (1, 2, 5);

-- LIKE (pattern matching)
SELECT * FROM STUDENT
WHERE Email LIKE '%@university.edu';

SELECT * FROM STUDENT
WHERE FirstName LIKE 'A%';  -- Starts with A

SELECT * FROM STUDENT
WHERE LastName LIKE '%son';  -- Ends with son

SELECT * FROM STUDENT
WHERE Phone LIKE '555-____';  -- _ matches single character

-- IS NULL / IS NOT NULL
SELECT * FROM STUDENT WHERE AdvisorID IS NULL;
SELECT * FROM STUDENT WHERE Email IS NOT NULL;
```

**ORDER BY - Sorting:**
```sql
-- Single column ascending
SELECT * FROM STUDENT ORDER BY GPA;

-- Single column descending
SELECT * FROM STUDENT ORDER BY GPA DESC;

-- Multiple columns
SELECT * FROM STUDENT
ORDER BY DepartmentID ASC, GPA DESC;

-- Using column position
SELECT FirstName, LastName, GPA
FROM STUDENT
ORDER BY 3 DESC;  -- Orders by GPA (3rd column)

-- NULL handling
SELECT * FROM STUDENT
ORDER BY AdvisorID NULLS FIRST;
```

**Aggregate Functions:**
```sql
-- COUNT
SELECT COUNT(*) AS TotalStudents FROM STUDENT;
SELECT COUNT(AdvisorID) AS StudentsWithAdvisor FROM STUDENT;
SELECT COUNT(DISTINCT DepartmentID) AS UniqueDepartments FROM STUDENT;

-- SUM
SELECT SUM(Credits) AS TotalCredits FROM COURSE;

-- AVG
SELECT AVG(GPA) AS AverageGPA FROM STUDENT;

-- MAX and MIN
SELECT MAX(GPA) AS HighestGPA, MIN(GPA) AS LowestGPA
FROM STUDENT;

-- Combined
SELECT 
    COUNT(*) AS TotalStudents,
    AVG(GPA) AS AvgGPA,
    MAX(GPA) AS MaxGPA,
    MIN(GPA) AS MinGPA,
    STDDEV(GPA) AS StdDevGPA
FROM STUDENT;
```

**GROUP BY - Grouping:**
```sql
-- Basic grouping
SELECT DepartmentID, COUNT(*) AS StudentCount
FROM STUDENT
GROUP BY DepartmentID;

-- Multiple aggregates
SELECT 
    DepartmentID,
    COUNT(*) AS StudentCount,
    AVG(GPA) AS AvgGPA,
    MAX(GPA) AS MaxGPA,
    MIN(GPA) AS MinGPA
FROM STUDENT
GROUP BY DepartmentID;

-- Multiple columns
SELECT DepartmentID, Status, COUNT(*) AS Count
FROM STUDENT
GROUP BY DepartmentID, Status;

-- With HAVING (filter groups)
SELECT DepartmentID, AVG(GPA) AS AvgGPA
FROM STUDENT
GROUP BY DepartmentID
HAVING AVG(GPA) > 3.5;

-- Complex HAVING
SELECT DepartmentID, COUNT(*) AS StudentCount
FROM STUDENT
GROUP BY DepartmentID
HAVING COUNT(*) > 100 AND AVG(GPA) > 3.0;
```

**JOINS - Combining Tables:**
```sql
-- INNER JOIN
SELECT S.StudentID, S.FirstName, S.LastName, D.DeptName
FROM STUDENT S
INNER JOIN DEPARTMENT D ON S.DepartmentID = D.DeptID;

-- LEFT JOIN (all from left, matching from right)
SELECT S.StudentID, S.FirstName, E.CourseID, E.Grade
FROM STUDENT S
LEFT JOIN ENROLLMENT E ON S.StudentID = E.StudentID;

-- RIGHT JOIN (all from right, matching from left)
SELECT S.FirstName, S.LastName, D.DeptName
FROM STUDENT S
RIGHT JOIN DEPARTMENT D ON S.DepartmentID = D.DeptID;

-- FULL OUTER JOIN (all from both)
SELECT S.StudentID, S.FirstName, E.CourseID
FROM STUDENT S
FULL OUTER JOIN ENROLLMENT E ON S.StudentID = E.StudentID;

-- CROSS JOIN (Cartesian product)
SELECT S.FirstName, C.CourseTitle
FROM STUDENT S
CROSS JOIN COURSE C;

-- Self-join
SELECT 
    E1.FirstName AS Employee,
    E2.FirstName AS Manager
FROM EMPLOYEE E1
LEFT JOIN EMPLOYEE E2 ON E1.ManagerID = E2.EmpID;

-- Multiple joins
SELECT 
    S.FirstName,
    S.LastName,
    C.CourseTitle,
    E.Grade,
    D.DeptName
FROM STUDENT S
JOIN ENROLLMENT E ON S.StudentID = E.StudentID
JOIN COURSE C ON E.CourseID = C.CourseID
JOIN DEPARTMENT D ON S.DepartmentID = D.DeptID;
```

**Subqueries:**
```sql
-- Subquery in WHERE
SELECT * FROM STUDENT
WHERE GPA > (SELECT AVG(GPA) FROM STUDENT);

-- Subquery with IN
SELECT * FROM STUDENT
WHERE DepartmentID IN (
    SELECT DeptID FROM DEPARTMENT 
    WHERE Building = 'Science Complex'
);

-- Correlated subquery
SELECT S1.*
FROM STUDENT S1
WHERE GPA > (
    SELECT AVG(GPA) 
    FROM STUDENT S2 
    WHERE S2.DepartmentID = S1.DepartmentID
);

-- Subquery in SELECT
SELECT 
    S.StudentID,
    S.FirstName,
    (SELECT COUNT(*) FROM ENROLLMENT E 
     WHERE E.StudentID = S.StudentID) AS CourseCount
FROM STUDENT S;

-- EXISTS
SELECT * FROM STUDENT S
WHERE EXISTS (
    SELECT 1 FROM ENROLLMENT E 
    WHERE E.StudentID = S.StudentID 
    AND E.Grade = 'A'
);
```

**SET Operations:**
```sql
-- UNION (removes duplicates)
SELECT FirstName, LastName FROM STUDENT
UNION
SELECT FirstName, LastName FROM ALUMNI;

-- UNION ALL (keeps duplicates)
SELECT DepartmentID FROM STUDENT
UNION ALL
SELECT DepartmentID FROM FACULTY;

-- INTERSECT
SELECT StudentID FROM ENROLLMENT WHERE Semester = 'Fall'
INTERSECT
SELECT StudentID FROM ENROLLMENT WHERE Semester = 'Spring';

-- EXCEPT (MINUS in Oracle)
SELECT StudentID FROM STUDENT
EXCEPT
SELECT StudentID FROM ENROLLMENT;
```

#### 3. UPDATE - Modifying Data

**Basic UPDATE:**
```sql
-- Single column, single row
UPDATE STUDENT
SET Email = 'newalice@university.edu'
WHERE StudentID = 1001;

-- Multiple columns
UPDATE STUDENT
SET 
    Email = 'alice.smith@university.edu',
    Phone = '555-1234',
    Status = 'Active'
WHERE StudentID = 1001;

-- Update all rows (DANGEROUS without WHERE!)
UPDATE PRODUCT
SET Price = Price * 1.10;  -- 10% price increase
```

**UPDATE with Calculations:**
```sql
-- Increase salary by 5%
UPDATE EMPLOYEE
SET Salary = Salary * 1.05
WHERE DepartmentID = 1;

-- Conditional update
UPDATE STUDENT
SET Status = 'Probation'
WHERE GPA < 2.0;

-- Multiple conditions
UPDATE EMPLOYEE
SET Salary = Salary * 1.10
WHERE DepartmentID = 1 
  AND HireDate < '2020-01-01'
  AND Performance = 'Excellent';
```

**UPDATE with Subquery:**
```sql
-- Update based on another table
UPDATE STUDENT
SET AdvisorID = (
    SELECT FacultyID 
    FROM FACULTY 
    WHERE DepartmentID = STUDENT.DepartmentID 
    LIMIT 1
)
WHERE AdvisorID IS NULL;

-- Update with aggregate
UPDATE DEPARTMENT D
SET TotalStudents = (
    SELECT COUNT(*) 
    FROM STUDENT S 
    WHERE S.DepartmentID = D.DeptID
);
```

**UPDATE with JOIN (MySQL):**
```sql
UPDATE STUDENT S
JOIN DEPARTMENT D ON S.DepartmentID = D.DeptID
SET S.DeptName = D.DeptName
WHERE D.Active = 1;
```

#### 4. DELETE - Removing Data

**Basic DELETE:**
```sql
-- Delete specific rows
DELETE FROM STUDENT
WHERE StudentID = 1001;

-- Delete with condition
DELETE FROM LOG_ENTRY
WHERE Timestamp < '2024-01-01';

-- Delete all rows (use TRUNCATE instead for performance)
DELETE FROM TEMP_TABLE;
```

**DELETE with Subquery:**
```sql
-- Delete students with no enrollments
DELETE FROM STUDENT
WHERE StudentID NOT IN (
    SELECT DISTINCT StudentID FROM ENROLLMENT
);

-- Delete old records
DELETE FROM LOG_ENTRY
WHERE Timestamp < (
    SELECT DATE_SUB(NOW(), INTERVAL 90 DAY)
);
```

**DELETE with JOIN (MySQL):**
```sql
DELETE S
FROM STUDENT S
JOIN DEPARTMENT D ON S.DepartmentID = D.DeptID
WHERE D.Active = 0;
```

### C. Database Interfaces

#### 1. JDBC (Java Database Connectivity)

**JDBC Architecture:**
```
┌─────────────────────┐
│ Java Application    │
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│    JDBC API         │
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│   JDBC Driver       │
│  (Type 1/2/3/4)     │
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│   Database (DBMS)   │
└─────────────────────┘
```

**JDBC Example:**
```java
import java.sql.*;

public class JDBCExample {
    // Database credentials
    static final String DB_URL = "jdbc:mysql://localhost:3306/UniversityDB";
    static final String USER = "root";
    static final String PASS = "password";
    
    public static void main(String[] args) {
        Connection conn = null;
        Statement stmt = null;
        ResultSet rs = null;
        
        try {
            // 1. Load JDBC driver (optional in modern Java)
            Class.forName("com.mysql.cj.jdbc.Driver");
            
            // 2. Establish connection
            conn = DriverManager.getConnection(DB_URL, USER, PASS);
            System.out.println("Connected to database");
            
            // 3. Create statement
            stmt = conn.createStatement();
            
            // 4. Execute query
            String sql = "SELECT StudentID, FirstName, LastName, GPA " +
                        "FROM STUDENT WHERE GPA >= 3.5";
            rs = stmt.executeQuery(sql);
            
            // 5. Process results
            while (rs.next()) {
                int id = rs.getInt("StudentID");
                String firstName = rs.getString("FirstName");
                String lastName = rs.getString("LastName");
                double gpa = rs.getDouble("GPA");
                
                System.out.println("ID: " + id + ", Name: " + 
                                 firstName + " " + lastName + 
                                 ", GPA: " + gpa);
            }
            
        } catch (SQLException e) {
            e.printStackTrace();
        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        } finally {
            // 6. Cleanup
            try {
                if (rs != null) rs.close();
                if (stmt != null) stmt.close();
                if (conn != null) conn.close();
            } catch (SQLException e) {
                e.printStackTrace();
            }
        }
    }
}
```

**Prepared Statements (Prevent SQL Injection):**
```java
public void insertStudent(int id, String firstName, String lastName, double gpa) {
    String sql = "INSERT INTO STUDENT (StudentID, FirstName, LastName, GPA) " +
                "VALUES (?, ?, ?, ?)";
    
    try (Connection conn = DriverManager.getConnection(DB_URL, USER, PASS);
         PreparedStatement pstmt = conn.prepareStatement(sql)) {
        
        pstmt.setInt(1, id);
        pstmt.setString(2, firstName);
        pstmt.setString(3, lastName);
        pstmt.setDouble(4, gpa);
        
        int rowsAffected = pstmt.executeUpdate();
        System.out.println(rowsAffected + " row(s) inserted");
        
    } catch (SQLException e) {
        e.printStackTrace();
    }
}
```

**Transaction Management:**
```java
public void transferFunds(int fromAccount, int toAccount, double amount) {
    Connection conn = null;
    try {
        conn = DriverManager.getConnection(DB_URL, USER, PASS);
        
        // Disable auto-commit
        conn.setAutoCommit(false);
        
        // Debit from account
        String debit = "UPDATE ACCOUNT SET Balance = Balance - ? WHERE AccountID = ?";
        try (PreparedStatement ps1 = conn.prepareStatement(debit)) {
            ps1.setDouble(1, amount);
            ps1.setInt(2, fromAccount);
            ps1.executeUpdate();
        }
        
        // Credit to account
        String credit = "UPDATE ACCOUNT SET Balance = Balance + ? WHERE AccountID = ?";
        try (PreparedStatement ps2 = conn.prepareStatement(credit)) {
            ps2.setDouble(1, amount);
            ps2.setInt(2, toAccount);
            ps2.executeUpdate();
        }
        
        // Commit transaction
        conn.commit();
        System.out.println("Transfer successful");
        
    } catch (SQLException e) {
        // Rollback on error
        if (conn != null) {
            try {
                conn.rollback();
                System.out.println("Transaction rolled back");
            } catch (SQLException ex) {
                ex.printStackTrace();
            }
        }
        e.printStackTrace();
    } finally {
        if (conn != null) {
            try {
                conn.setAutoCommit(true);
                conn.close();
            } catch (SQLException e) {
                e.printStackTrace();
            }
        }
    }
}
```

#### 2. ODBC (Open Database Connectivity)

**ODBC Architecture:**
```
┌─────────────────────┐
│  Application        │
│  (C++, Python, etc.)│
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│   ODBC API          │
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│  ODBC Driver        │
│   Manager           │
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│  Database-specific  │
│  ODBC Driver        │
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│  Database (DBMS)    │
└─────────────────────┘
```

**Python ODBC Example (pyodbc):**
```python
import pyodbc

# Connection string
conn_str = (
    'DRIVER={MySQL ODBC 8.0 Driver};'
    'SERVER=localhost;'
    'DATABASE=UniversityDB;'
    'UID=root;'
    'PWD=password;'
)

# Connect
conn = pyodbc.connect(conn_str)
cursor = conn.cursor()

# Execute query
cursor.execute("SELECT StudentID, FirstName, LastName, GPA FROM STUDENT WHERE GPA >= 3.5")

# Fetch results
for row in cursor.fetchall():
    print(f"ID: {row.StudentID}, Name: {row.FirstName} {row.LastName}, GPA: {row.GPA}")

# Insert data
cursor.execute("""
    INSERT INTO STUDENT (StudentID, FirstName, LastName, GPA)
    VALUES (?, ?, ?, ?)
""", (1007, 'Grace', 'Hopper', 4.0))

conn.commit()

# Close
cursor.close()
conn.close()
```

#### 3. ORM (Object-Relational Mapping)

**Concept:** Map database tables to programming language objects.

**Benefits:**
- Write code in native language instead of SQL
- Database independence
- Reduced boilerplate
- Type safety
- Automatic query optimization

**Hibernate (Java ORM) Example:**

**Entity Class:**
```java
import javax.persistence.*;

@Entity
@Table(name = "STUDENT")
public class Student {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "StudentID")
    private int studentId;
    
    @Column(name = "FirstName", nullable = false, length = 50)
    private String firstName;
    
    @Column(name = "LastName", nullable = false, length = 50)
    private String lastName;
    
    @Column(name = "Email", unique = true)
    private String email;
    
    @Column(name = "GPA")
    private double gpa;
    
    @ManyToOne
    @JoinColumn(name = "DepartmentID")
    private Department department;
    
    @OneToMany(mappedBy = "student", cascade = CascadeType.ALL)
    private List<Enrollment> enrollments;
    
    // Constructors, getters, setters
    public Student() {}
    
    public Student(String firstName, String lastName, String email, double gpa) {
        this.firstName = firstName;
        this.lastName = lastName;
        this.email = email;
        this.gpa = gpa;
    }
    
    // Getters and setters...
}
```

**CRUD Operations:**
```java
import org.hibernate.Session;
import org.hibernate.Transaction;

public class StudentDAO {
    
    // Create
    public void saveStudent(Student student) {
        Transaction transaction = null;
        try (Session session = HibernateUtil.getSessionFactory().openSession()) {
            transaction = session.beginTransaction();
            session.save(student);
            transaction.commit();
        } catch (Exception e) {
            if (transaction != null) transaction.rollback();
            e.printStackTrace();
        }
    }
    
    // Read
    public Student getStudent(int id) {
        try (Session session = HibernateUtil.getSessionFactory().openSession()) {
            return session.get(Student.class, id);
        }
    }
    
    // Read all
    public List<Student> getAllStudents() {
        try (Session session = HibernateUtil.getSessionFactory().openSession()) {
            return session.createQuery("FROM Student", Student.class).list();
        }
    }
    
    // Update
    public void updateStudent(Student student) {
        Transaction transaction = null;
        try (Session session = HibernateUtil.getSessionFactory().openSession()) {
            transaction = session.beginTransaction();
            session.update(student);
            transaction.commit();
        } catch (Exception e) {
            if (transaction != null) transaction.rollback();
            e.printStackTrace();
        }
    }
    
    // Delete
    public void deleteStudent(int id) {
        Transaction transaction = null;
        try (Session session = HibernateUtil.getSessionFactory().openSession()) {
            transaction = session.beginTransaction();
            Student student = session.get(Student.class, id);
            if (student != null) {
                session.delete(student);
            }
            transaction.commit();
        } catch (Exception e) {
            if (transaction != null) transaction.rollback();
            e.printStackTrace();
        }
    }
    
    // Custom query
    public List<Student> getStudentsByGPA(double minGPA) {
        try (Session session = HibernateUtil.getSessionFactory().openSession()) {
            return session.createQuery(
                "FROM Student WHERE gpa >= :minGPA", Student.class)
                .setParameter("minGPA", minGPA)
                .list();
        }
    }
}
```

**SQLAlchemy (Python ORM) Example:**
```python
from sqlalchemy import create_engine, Column, Integer, String, Float, ForeignKey
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker, relationship

Base = declarative_base()

# Define model
class Student(Base):
    __tablename__ = 'STUDENT'
    
    student_id = Column('StudentID', Integer, primary_key=True)
    first_name = Column('FirstName', String(50), nullable=False)
    last_name = Column('LastName', String(50), nullable=False)
    email = Column('Email', String(100), unique=True)
    gpa = Column('GPA', Float)
    department_id = Column('DepartmentID', Integer, ForeignKey('DEPARTMENT.DeptID'))
    
    # Relationship
    department = relationship("Department", back_populates="students")
    
    def __repr__(self):
        return f"<Student(id={self.student_id}, name='{self.first_name} {self.last_name}')>"

# Create engine and session
engine = create_engine('mysql+pymysql://root:password@localhost/UniversityDB')
Session = sessionmaker(bind=engine)
session = Session()

# Create
new_student = Student(
    first_name='Ada',
    last_name='Lovelace',
    email='ada@university.edu',
    gpa=4.0
)
session.add(new_student)
session.commit()

# Read
student = session.query(Student).filter_by(student_id=1001).first()
print(student)

# Read all
all_students = session.query(Student).all()

# Query with condition
high_gpa_students = session.query(Student).filter(Student.gpa >= 3.5).all()

# Update
student = session.query(Student).filter_by(student_id=1001).first()
student.gpa = 3.95
session.commit()

# Delete
student = session.query(Student).filter_by(student_id=1001).first()
session.delete(student)
session.commit()

# Close session
session.close()
```

## 5. Definitions & Key Terminology

| Term | Definition |
| :--- | :--- |
| **DDL** | Data Definition Language - defines database schema structure |
| **DML** | Data Manipulation Language - manipulates data within schema |
| **Constraint** | Rule enforcing data integrity (PK, FK, UNIQUE, CHECK, NOT NULL) |
| **Index** | Data structure to speed up data retrieval |
| **Primary Key** | Unique identifier for table rows |
| **Foreign Key** | References primary key of another table (referential integrity) |
| **CASCADE** | Propagate delete/update to related rows |
| **RESTRICT** | Prevent delete/update if references exist |
| **JDBC** | Java Database Connectivity - Java API for database access |
| **ODBC** | Open Database Connectivity - standard API for database access |
| **ORM** | Object-Relational Mapping - maps objects to database tables |
| **Prepared Statement** | Precompiled SQL statement (prevents SQL injection) |
| **Transaction** | Logical unit of work (all or nothing) |
| **Connection Pool** | Reusable database connections for performance |

## 6. Visual Learning 🎨

### 📊 Diagram 1: DDL vs DML

```
┌────────────────────────────────────────────┐
│              DDL (Structure)               │
├────────────────────────────────────────────┤
│ CREATE TABLE                               │
│ ALTER TABLE                                │
│ DROP TABLE                                 │
│ CREATE INDEX                               │
│                                            │
│ Changes: Schema/Structure                  │
│ Auto-commit: Yes (usually)                 │
│ Rollback: No (usually)                     │
└────────────────────────────────────────────┘

┌────────────────────────────────────────────┐
│              DML (Data)                    │
├────────────────────────────────────────────┤
│ SELECT                                     │
│ INSERT                                     │
│ UPDATE                                     │
│ DELETE                                     │
│                                            │
│ Changes: Data/Content                      │
│ Auto-commit: No                            │
│ Rollback: Yes                              │
└────────────────────────────────────────────┘
```

### 📊 Table 1: Constraint Types

| Constraint | Purpose | Example |
| :--- | :--- | :--- |
| **PRIMARY KEY** | Unique identifier | `StudentID INT PRIMARY KEY` |
| **FOREIGN KEY** | Referential integrity | `FOREIGN KEY (DeptID) REFERENCES DEPARTMENT(DeptID)` |
| **UNIQUE** | No duplicates | `Email VARCHAR(100) UNIQUE` |
| **CHECK** | Domain constraint | `GPA DECIMAL(3,2) CHECK (GPA BETWEEN 0 AND 4)` |
| **NOT NULL** | Mandatory value | `FirstName VARCHAR(50) NOT NULL` |
| **DEFAULT** | Default value | `Status VARCHAR(20) DEFAULT 'Active'` |

### 📊 Table 2: Interface Comparison

| Feature | JDBC | ODBC | ORM |
| :--- | :---: | :---: | :---: |
| **Language** | Java only | Multi-language | Language-specific |
| **SQL Required** | Yes | Yes | Minimal |
| **Learning Curve** | Medium | Medium | High |
| **Performance** | High | High | Medium |
| **Type Safety** | Manual | Manual | Automatic |
| **Database Independence** | Medium | High | High |
| **Boilerplate Code** | High | High | Low |

## 7. Solved Examples

### Example 1: Complete University Schema

**Problem:** Create a complete university database with students, courses, departments, and enrollments.

**Solution:**
```sql
-- 1. DEPARTMENT table
CREATE TABLE DEPARTMENT (
    DeptID INT PRIMARY KEY AUTO_INCREMENT,
    DeptName VARCHAR(100) NOT NULL UNIQUE,
    Building VARCHAR(50),
    Budget DECIMAL(12,2) CHECK (Budget >= 0),
    HeadOfDept INT
);

-- 2. FACULTY table
CREATE TABLE FACULTY (
    FacultyID INT PRIMARY KEY AUTO_INCREMENT,
    FirstName VARCHAR(50) NOT NULL,
    LastName VARCHAR(50) NOT NULL,
    DeptID INT,
    Salary DECIMAL(10,2) CHECK (Salary > 0),
    HireDate DATE DEFAULT CURRENT_DATE,
    Email VARCHAR(100) UNIQUE,
    FOREIGN KEY (DeptID) REFERENCES DEPARTMENT(DeptID)
);

-- 3. STUDENT table
CREATE TABLE STUDENT (
    StudentID INT PRIMARY KEY AUTO_INCREMENT,
    FirstName VARCHAR(50) NOT NULL,
    LastName VARCHAR(50) NOT NULL,
    Email VARCHAR(100) NOT NULL UNIQUE,
    DateOfBirth DATE,
    DeptID INT,
    AdvisorID INT,
    GPA DECIMAL(3,2) CHECK (GPA >= 0.0 AND GPA <= 4.0),
    EnrollmentDate DATE DEFAULT CURRENT_DATE,
    FOREIGN KEY (DeptID) REFERENCES DEPARTMENT(DeptID),
    FOREIGN KEY (AdvisorID) REFERENCES FACULTY(FacultyID)
);

-- 4. COURSE table
CREATE TABLE COURSE (
    CourseID VARCHAR(10) PRIMARY KEY,
    Title VARCHAR(100) NOT NULL,
    DeptID INT,
    Credits INT CHECK (Credits BETWEEN 1 AND 6),
    InstructorID INT,
    MaxEnrollment INT CHECK (MaxEnrollment > 0),
    FOREIGN KEY (DeptID) REFERENCES DEPARTMENT(DeptID),
    FOREIGN KEY (InstructorID) REFERENCES FACULTY(FacultyID)
);

-- 5. ENROLLMENT table
CREATE TABLE ENROLLMENT (
    EnrollmentID INT PRIMARY KEY AUTO_INCREMENT,
    StudentID INT,
    CourseID VARCHAR(10),
    Semester VARCHAR(20),
    Year INT,
    Grade CHAR(2),
    EnrollDate DATE DEFAULT CURRENT_DATE,
    UNIQUE (StudentID, CourseID, Semester, Year),
    FOREIGN KEY (StudentID) REFERENCES STUDENT(StudentID) ON DELETE CASCADE,
    FOREIGN KEY (CourseID) REFERENCES COURSE(CourseID) ON DELETE RESTRICT,
    CHECK (Year >= 2000 AND Year <= 2100),
    CHECK (Grade IN ('A', 'A-', 'B+', 'B', 'B-', 'C+', 'C', 'D', 'F'))
);

-- Add head of department foreign key after FACULTY table exists
ALTER TABLE DEPARTMENT
ADD FOREIGN KEY (HeadOfDept) REFERENCES FACULTY(FacultyID);

-- Create indices
CREATE INDEX idx_student_dept ON STUDENT(DeptID);
CREATE INDEX idx_student_advisor ON STUDENT(AdvisorID);
CREATE INDEX idx_enrollment_student ON ENROLLMENT(StudentID);
CREATE INDEX idx_enrollment_course ON ENROLLMENT(CourseID);
```

### Example 2: Complex Query - Top 5 Departments

**Problem:** Find top 5 departments by average student GPA, showing department name, student count, and average GPA.

**Solution:**
```sql
SELECT 
    D.DeptName,
    COUNT(S.StudentID) AS StudentCount,
    ROUND(AVG(S.GPA), 2) AS AvgGPA,
    MAX(S.GPA) AS HighestGPA,
    MIN(S.GPA) AS LowestGPA
FROM DEPARTMENT D
LEFT JOIN STUDENT S ON D.DeptID = S.DeptID
GROUP BY D.DeptID, D.DeptName
HAVING COUNT(S.StudentID) >= 10  -- At least 10 students
ORDER BY AvgGPA DESC
LIMIT 5;
```

### Example 3: Transaction - Course Enrollment

**Problem:** Enroll a student in a course, checking prerequisites and capacity.

**Solution:**
```sql
DELIMITER $$

CREATE PROCEDURE EnrollStudent(
    IN p_StudentID INT,
    IN p_CourseID VARCHAR(10),
    IN p_Semester VARCHAR(20),
    IN p_Year INT
)
BEGIN
    DECLARE v_CurrentEnrollment INT;
    DECLARE v_MaxEnrollment INT;
    DECLARE v_PrereqMet BOOLEAN DEFAULT TRUE;
    
    -- Start transaction
    START TRANSACTION;
    
    -- Check current enrollment count
    SELECT COUNT(*) INTO v_CurrentEnrollment
    FROM ENROLLMENT
    WHERE CourseID = p_CourseID 
      AND Semester = p_Semester 
      AND Year = p_Year;
    
    -- Get max enrollment
    SELECT MaxEnrollment INTO v_MaxEnrollment
    FROM COURSE
    WHERE CourseID = p_CourseID;
    
    -- Check if course is full
    IF v_CurrentEnrollment >= v_MaxEnrollment THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Course is full';
    END IF;
    
    -- Check if already enrolled
    IF EXISTS (
        SELECT 1 FROM ENROLLMENT 
        WHERE StudentID = p_StudentID 
          AND CourseID = p_CourseID 
          AND Semester = p_Semester 
          AND Year = p_Year
    ) THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Already enrolled in this course';
    END IF;
    
    -- Insert enrollment
    INSERT INTO ENROLLMENT (StudentID, CourseID, Semester, Year)
    VALUES (p_StudentID, p_CourseID, p_Semester, p_Year);
    
    -- Commit transaction
    COMMIT;
    
    SELECT 'Enrollment successful' AS Result;
    
END$$

DELIMITER ;

-- Usage
CALL EnrollStudent(1001, 'CS301', 'Fall', 2025);
```

## 8. Practice Questions

### Conceptual Questions
1. Explain the difference between TRUNCATE and DELETE. When would you use each?
2. Why are prepared statements important for preventing SQL injection?
3. What is the purpose of indexing? What are the trade-offs?
4. Compare JDBC and ORM approaches. What are the pros and cons of each?
5. Explain the CASCADE vs RESTRICT options for foreign keys.

### Analytical Questions
6. Design a database schema for an e-commerce system (products, orders, customers, payments).
7. Write a query to find students who are enrolled in more than 5 courses in the current semester.
8. Explain how you would optimize a slow query on a large table.
9. What's the difference between HAVING and WHERE? Provide examples.
10. How do you handle concurrency in database transactions?

### Application Questions
11. Write DDL to create a library management system (books, members, checkouts).
12. Write DML to find the top 10 best-selling products in the last month.
13. Implement a JDBC program to perform CRUD operations on a Student table.
14. Create a view that shows each department's enrollment statistics.
15. Write a transaction to transfer inventory between warehouses with error handling.

## 9. Common Misconceptions

### ❌ Misconception 1: "TRUNCATE is the same as DELETE"
**✅ Reality:** TRUNCATE is DDL (can't rollback usually), removes all rows, resets AUTO_INCREMENT. DELETE is DML (can rollback), can have WHERE clause, preserves identity.

### ❌ Misconception 2: "More indexes = faster database"
**✅ Reality:** Indexes speed reads but slow writes. Too many indexes waste space and slow INSERT/UPDATE/DELETE operations.

### ❌ Misconception 3: "ORM eliminates need to understand SQL"
**✅ Reality:** Understanding SQL is crucial for optimization, complex queries, and debugging. ORMs generate SQL, but you need to know what they're doing.

### ❌ Misconception 4: "Connection pooling is only for large applications"
**✅ Reality:** Even small applications benefit from connection pooling. Creating connections is expensive; reusing them improves performance significantly.

### ❌ Misconception 5: "Views store data"
**✅ Reality:** Regular views are virtual (stored query definition only). Materialized views store physical data.

## 10. Quick Revision Notes

### Key DDL Commands:
```sql
CREATE TABLE/DATABASE/INDEX
ALTER TABLE (ADD/MODIFY/DROP column)
DROP TABLE/DATABASE/INDEX
TRUNCATE TABLE
```

### Key DML Commands:
```sql
SELECT (FROM, WHERE, GROUP BY, HAVING, ORDER BY)
INSERT INTO ... VALUES
UPDATE ... SET ... WHERE
DELETE FROM ... WHERE
```

### Key Constraints:
- PRIMARY KEY, FOREIGN KEY, UNIQUE
- CHECK, NOT NULL, DEFAULT
- CASCADE, RESTRICT, SET NULL

### JDBC Steps:
1. Load driver
2. Get connection
3. Create statement/prepared statement
4. Execute query
5. Process results
6. Close resources

### ORM Benefits:
- Less boilerplate code
- Type safety
- Database independence
- Automatic query generation

## 11. Further Reading

### Books:
1. **"SQL Performance Explained"** by Markus Winand
2. **"High Performance MySQL"** by Baron Schwartz
3. **"Java Persistence with Hibernate"** by Christian Bauer

### Online Resources:
1. **W3Schools SQL:** https://www.w3schools.com/sql/
2. **JDBC Tutorial:** https://docs.oracle.com/javase/tutorial/jdbc/
3. **SQLZoo:** https://sqlzoo.net/

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 04: Data Independence and Languages](Chapter_04_Data_Independence_and_Languages.md) | [🏠 Table of Contents](../../../README.md) | [Next: Chapter 06: Overall Database Structure ➡️](Chapter_06_Overall_Database_Structure.md)

</div>

