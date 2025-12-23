# Chapter 09: Relational Data Model and Language

## 1. Chapter Objective
Formalize the relational model: relations, tuples, attributes, keys, and constraints; understand the theoretical languages (Relational Algebra and Calculus) that underpin SQL and reason about correctness and optimization.

## 2. Syllabus Coverage
- Relations and schemas; domains and integrity constraints
- Keys: superkey, candidate key, primary key, alternate keys; foreign keys
- Integrity: entity, referential, domain, tuple constraints
- Languages: Relational Algebra (procedural) and Relational Calculus (declarative)

## 3. Conceptual Introduction
The relational model represents data as sets of tuples in relations (tables). This abstraction enables a solid mathematical foundation for querying and optimizing. SQL is the practical interface, but its behavior mirrors these formal languages.

## 4. Core Theory Explanation

### A. Relational Basics
- Relation: a set of tuples sharing the same attributes (order of tuples is irrelevant)
- Schema: R(A1:D1, A2:D2, ...); each attribute Ai draws values from domain Di
- Tuple: mapping from attributes to domain values; no duplicate tuples in a relation (set semantics)

### B. Keys and Constraints
- Superkey: set of attributes that uniquely identify a tuple
- Candidate key: minimal superkey (no proper subset is still a superkey)
- Primary key: chosen candidate key to uniquely identify tuples
- Alternate keys: remaining candidate keys not chosen as primary
- Foreign key: references primary/candidate key of another relation

Integrity constraints:
- Entity integrity: primary key attributes cannot be NULL
- Referential integrity: FK values must appear in referenced key or be NULL (if allowed)
- Domain constraints: values must belong to declared type/domain
- Tuple constraints: general predicates over attributes

### C. Example Schema
```
STUDENT(StudentID, Name, Dept, GPA)
COURSE(CourseID, Title, Credits)
ENROLLMENT(StudentID, CourseID, Semester, Grade)
```

Keys:
- STUDENT: key(StudentID)
- COURSE: key(CourseID)
- ENROLLMENT: key(StudentID, CourseID, Semester); FKs to STUDENT and COURSE

SQL constraints:
```sql
CREATE TABLE ENROLLMENT (
	StudentID INT REFERENCES STUDENT(StudentID),
	CourseID VARCHAR(10) REFERENCES COURSE(CourseID),
	Semester VARCHAR(10) NOT NULL,
	Grade CHAR(2) CHECK (Grade IN ('A','A-','B+','B','B-','C+','C','D','F')),
	PRIMARY KEY (StudentID, CourseID, Semester)
);
```

### D. Relational Algebra (RA) — Procedural
Operators (classic):
- Selection σ: filter rows by predicate
- Projection π: select subset of columns
- Rename ρ: rename relation/attributes
- Union ∪, Set difference −, Intersection ∩
- Cartesian product ×
- Join ⨝ (theta, equi, natural), Division ÷

Example queries:
```
StudentsWithA := π Name (σ Grade='A' (STUDENT ⨝ ENROLLMENT))

CSStudents := σ Dept='CS' (STUDENT)
HighCGPA := σ GPA ≥ 9.0 (STUDENT)
CSHigh := CSStudents ∩ HighCGPA
```

### E. Relational Calculus — Declarative Foundation
Two flavors: Tuple Relational Calculus (TRC) and Domain Relational Calculus (DRC). Calculus specifies the properties of desired answers rather than the procedure.

Safety: A calculus expression is safe if it yields a finite result for finite input (bounded by relations). SQL corresponds to safe calculus.

### F. From RA/RC to SQL
```sql
-- RA: π Name (σ Dept='CS' ∧ GPA ≥ 9 (STUDENT))
SELECT Name FROM STUDENT WHERE Dept='CS' AND GPA >= 9.0;

-- RA join
SELECT s.Name, e.Grade
FROM STUDENT s
JOIN ENROLLMENT e ON s.StudentID = e.StudentID
WHERE e.CourseID = 'DBMS';
```

## 5. Definitions & Key Terminology
- Relation, tuple, attribute, domain
- Key types: superkey, candidate, primary, alternate
- Foreign key, referential integrity, entity integrity
- RA operators: σ, π, ρ, ∪, −, ∩, ×, ⨝, ÷
- Safety in calculus, declarative vs procedural languages

## 6. Visual Learning
```
	 STUDENT(StudentID, Name, Dept, GPA)
						▲
						│ 1..*    ENROLLMENT(StudentID, CourseID, Semester, Grade)
						│────────►  (FK to STUDENT, COURSE)
																	 ▲
																	 │ 1..*
														COURSE(CourseID, Title, Credits)
```

## 7. Worked Examples

### 7.1 Keys and FKs
Given ENROLLMENT, prove (StudentID, CourseID, Semester) is a minimal key: no proper subset uniquely identifies a tuple; show counterexamples for subsets.

### 7.2 RA to SQL Translation
RA: π Name (σ Grade∈{'A','A-'} (STUDENT ⨝ ENROLLMENT))
SQL:
```sql
SELECT DISTINCT s.Name
FROM STUDENT s
JOIN ENROLLMENT e ON s.StudentID = e.StudentID
WHERE e.Grade IN ('A','A-');
```

### 7.3 Referential Integrity in Practice
```sql
-- Prevent delete if enrollments exist
ALTER TABLE ENROLLMENT
	ADD CONSTRAINT fk_enr_student FOREIGN KEY (StudentID)
	REFERENCES STUDENT(StudentID) ON DELETE RESTRICT;

-- Cascade delete enrollments when course is removed (policy-dependent)
ALTER TABLE ENROLLMENT
	ADD CONSTRAINT fk_enr_course FOREIGN KEY (CourseID)
	REFERENCES COURSE(CourseID) ON DELETE CASCADE;
```

## 8. Practice Questions
- Identify superkeys and candidate keys for a given schema
- Express queries in RA and convert to SQL
- Show a DRC expression for “students not enrolled in any course” and discuss safety
- Add appropriate constraints to enforce domain and referential rules

## 9. Common Misconceptions
- “Primary key must be a single attribute” → Composite keys are common
- “NULLs are allowed in primary key” → Violates entity integrity
- “Set semantics always hold in SQL” → SQL allows bags/multisets; use DISTINCT when needed

## 10. Quick Revision
- Relation basics, keys, and integrity constraints
- RA operators and intuition; RC safety
- SQL mirrors RA/RC semantics with practical extensions

## 11. Resources
- Codd’s relational model papers; standard DB textbooks
- PostgreSQL documentation on constraints; SQL language references
