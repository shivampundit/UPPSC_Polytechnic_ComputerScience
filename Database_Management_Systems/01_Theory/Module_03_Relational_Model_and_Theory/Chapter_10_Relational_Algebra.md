# Chapter 10: Relational Algebra

## 1. Chapter Objective
To master relational algebra—the formal query language for relational databases that provides the theoretical foundation for SQL and query optimization. Understand all operators, their semantics, and how to express complex queries algebraically.

## 2. Syllabus Coverage
* **Topic:** Relational Algebra
* **Module:** 03 (Relational Model and Theory)
* **Key Areas:** Selection, Projection, Set operations, Joins, Division, Query composition, Optimization

## 3. Conceptual Introduction
Relational algebra is a procedural query language that operates on relations (tables) and produces relations as output. It forms the mathematical foundation for database query languages like SQL and is essential for understanding query optimization.

* **The Big Picture:** Just as arithmetic has operations (+, −, ×, ÷) on numbers, relational algebra has operations (σ, π, ⨝, ∪) on relations. These operations can be combined to express any query, and understanding them helps you write better SQL and understand how databases optimize queries.

* **Real-World Analogy:** Think of relational algebra as a recipe language. Each operation is like a cooking step: Selection is "filter ingredients," Projection is "pick specific ingredients," Join is "combine ingredients," and Union is "merge two dishes." By chaining these steps, you create complex queries, just like following a recipe creates a dish.

## 4. Core Theory Explanation

### A. Fundamental Concepts

#### 1. Relation (Table)

A relation is a set of tuples (rows) with named attributes (columns).

**Example Relations:**

**STUDENT:**
```
┌───────────┬────────────┬──────────┬────────┐
│ StudentID │    Name    │  Major   │   GPA  │
├───────────┼────────────┼──────────┼────────┤
│   1001    │   Alice    │    CS    │  3.8   │
│   1002    │    Bob     │    EE    │  3.5   │
│   1003    │   Carol    │    CS    │  3.9   │
│   1004    │    Dave    │   MATH   │  3.6   │
│   1005    │    Eve     │    CS    │  3.7   │
└───────────┴────────────┴──────────┴────────┘
```

**ENROLLMENT:**
```
┌───────────┬──────────┬───────┬──────────────┐
│ StudentID │ CourseID │ Grade │  Semester    │
├───────────┼──────────┼───────┼──────────────┤
│   1001    │   CS101  │   A   │  Fall2024    │
│   1001    │   CS201  │   B   │  Fall2024    │
│   1002    │   EE101  │   A   │  Fall2024    │
│   1003    │   CS101  │   A   │  Fall2024    │
│   1003    │   CS201  │   A   │  Fall2024    │
│   1004    │  MATH101 │   B   │  Fall2024    │
└───────────┴──────────┴───────┴──────────────┘
```

**COURSE:**
```
┌──────────┬────────────────┬─────────┬─────────┐
│ CourseID │  CourseName    │ Credits │  Dept   │
├──────────┼────────────────┼─────────┼─────────┤
│  CS101   │ Programming    │    3    │   CS    │
│  CS201   │ Data Structure │    4    │   CS    │
│  EE101   │ Circuits       │    3    │   EE    │
│ MATH101  │ Calculus       │    4    │  MATH   │
│  CS301   │ Algorithms     │    4    │   CS    │
└──────────┴────────────────┴─────────┴─────────┘
```

#### 2. Closure Property

**Definition:** The result of any relational algebra operation is also a relation.

**Significance:** Operations can be composed (nested).

```
Result = π Name (σ GPA>3.7 (STUDENT))
         └─────┬──────┘ └──────┬──────┘
              Output    Output is input
           (Relation)     to next op
```

### B. Unary Operations (Single Relation)

#### 1. Selection (σ) - Filter Rows

**Notation:** σ<sub>condition</sub>(R)

**Definition:** Select tuples (rows) from relation R that satisfy the condition.

**Properties:**
- Filters rows (horizontal subset)
- Does NOT change schema (same columns)
- Result has same or fewer rows

**Condition Syntax:**
- Comparison: =, ≠, <, >, ≤, ≥
- Logical: ∧ (AND), ∨ (OR), ¬ (NOT)
- Examples: `GPA > 3.5`, `Major='CS' ∧ GPA≥3.8`

**Example 1: Simple Selection**

```
σ Major='CS' (STUDENT)

Input: STUDENT
┌───────────┬────────────┬──────────┬────────┐
│ StudentID │    Name    │  Major   │   GPA  │
├───────────┼────────────┼──────────┼────────┤
│   1001    │   Alice    │    CS    │  3.8   │
│   1002    │    Bob     │    EE    │  3.5   │
│   1003    │   Carol    │    CS    │  3.9   │
│   1004    │    Dave    │   MATH   │  3.6   │
│   1005    │    Eve     │    CS    │  3.7   │
└───────────┴────────────┴──────────┴────────┘

Output:
┌───────────┬────────────┬──────────┬────────┐
│ StudentID │    Name    │  Major   │   GPA  │
├───────────┼────────────┼──────────┼────────┤
│   1001    │   Alice    │    CS    │  3.8   │ ← Kept
│   1003    │   Carol    │    CS    │  3.9   │ ← Kept
│   1005    │    Eve     │    CS    │  3.7   │ ← Kept
└───────────┴────────────┴──────────┴────────┘
```

**Example 2: Compound Condition**

```
σ Major='CS' ∧ GPA>3.7 (STUDENT)

Output:
┌───────────┬────────────┬──────────┬────────┐
│ StudentID │    Name    │  Major   │   GPA  │
├───────────┼────────────┼──────────┼────────┤
│   1001    │   Alice    │    CS    │  3.8   │ ← CS and GPA>3.7
│   1003    │   Carol    │    CS    │  3.9   │ ← CS and GPA>3.7
└───────────┴────────────┴──────────┴────────┘
```

**Example 3: OR Condition**

```
σ Major='CS' ∨ GPA>3.7 (STUDENT)

Output:
┌───────────┬────────────┬──────────┬────────┐
│ StudentID │    Name    │  Major   │   GPA  │
├───────────┼────────────┼──────────┼────────┤
│   1001    │   Alice    │    CS    │  3.8   │ ← CS=true OR GPA>3.7=true
│   1003    │   Carol    │    CS    │  3.9   │ ← CS=true OR GPA>3.7=true
│   1005    │    Eve     │    CS    │  3.7   │ ← CS=true OR GPA>3.7=false
└───────────┴────────────┴──────────┴────────┘
```

**SQL Equivalent:**
```sql
SELECT * FROM STUDENT WHERE Major='CS';
SELECT * FROM STUDENT WHERE Major='CS' AND GPA>3.7;
SELECT * FROM STUDENT WHERE Major='CS' OR GPA>3.7;
```

#### 2. Projection (π) - Select Columns

**Notation:** π<sub>A1, A2, ..., An</sub>(R)

**Definition:** Select specific attributes (columns) from relation R and eliminate duplicates.

**Properties:**
- Filters columns (vertical subset)
- Removes duplicate tuples
- Result may have fewer columns and rows

**Example 1: Simple Projection**

```
π Name, Major (STUDENT)

Input: STUDENT
┌───────────┬────────────┬──────────┬────────┐
│ StudentID │    Name    │  Major   │   GPA  │
├───────────┼────────────┼──────────┼────────┤
│   1001    │   Alice    │    CS    │  3.8   │
│   1002    │    Bob     │    EE    │  3.5   │
│   1003    │   Carol    │    CS    │  3.9   │
│   1004    │    Dave    │   MATH   │  3.6   │
│   1005    │    Eve     │    CS    │  3.7   │
└───────────┴────────────┴──────────┴────────┘

Output:
┌────────────┬──────────┐
│    Name    │  Major   │
├────────────┼──────────┤
│   Alice    │    CS    │
│    Bob     │    EE    │
│   Carol    │    CS    │
│    Dave    │   MATH   │
│    Eve     │    CS    │
└────────────┴──────────┘
```

**Example 2: Projection with Duplicates**

```
π Major (STUDENT)

Before duplicate elimination:
┌──────────┐
│  Major   │
├──────────┤
│    CS    │
│    EE    │
│    CS    │ ← Duplicate
│   MATH   │
│    CS    │ ← Duplicate
└──────────┘

After duplicate elimination:
┌──────────┐
│  Major   │
├──────────┤
│    CS    │
│    EE    │
│   MATH   │
└──────────┘
```

**SQL Equivalent:**
```sql
SELECT Name, Major FROM STUDENT;
SELECT DISTINCT Major FROM STUDENT;  -- Projection removes duplicates automatically
```

#### 3. Rename (ρ) - Rename Relation/Attributes

**Notation:** 
- ρ<sub>S</sub>(R) - Rename relation R to S
- ρ<sub>S(A1, A2, ...)</sub>(R) - Rename relation and attributes

**Definition:** Give new name to relation and/or its attributes.

**Use Cases:**
- Avoid ambiguity in joins
- Self-joins
- Clarity in complex queries

**Example:**

```
ρ INSTRUCTOR(IID, IName, IDept, ISalary) (PROFESSOR)

Original: PROFESSOR(ProfID, Name, Dept, Salary)
Renamed:  INSTRUCTOR(IID, IName, IDept, ISalary)
```

**Self-Join Example:**

```
Find pairs of students with the same major:

ρ S1 (STUDENT) × ρ S2 (STUDENT)

Creates two copies:
- S1.StudentID, S1.Name, S1.Major, S1.GPA
- S2.StudentID, S2.Name, S2.Major, S2.GPA

Now can compare S1.Major = S2.Major
```

**SQL Equivalent:**
```sql
SELECT * FROM PROFESSOR AS INSTRUCTOR(IID, IName, IDept, ISalary);
```

### C. Set Operations (Binary)

#### 1. Union (∪) - Combine Relations

**Notation:** R ∪ S

**Definition:** All tuples in R or S or both (set union).

**Prerequisites (Union Compatibility):**
- R and S must have same number of attributes
- Corresponding attributes must have compatible domains
- Attribute names may differ

**Properties:**
- Commutative: R ∪ S = S ∪ R
- Associative: (R ∪ S) ∪ T = R ∪ (S ∪ T)
- Eliminates duplicates

**Example:**

```
CS_STUDENTS:
┌───────────┬────────────┐
│ StudentID │    Name    │
├───────────┼────────────┤
│   1001    │   Alice    │
│   1003    │   Carol    │
│   1005    │    Eve     │
└───────────┴────────────┘

EE_STUDENTS:
┌───────────┬────────────┐
│ StudentID │    Name    │
├───────────┼────────────┤
│   1002    │    Bob     │
│   1003    │   Carol    │ ← Appears in both
└───────────┴────────────┘

CS_STUDENTS ∪ EE_STUDENTS:
┌───────────┬────────────┐
│ StudentID │    Name    │
├───────────┼────────────┤
│   1001    │   Alice    │
│   1002    │    Bob     │
│   1003    │   Carol    │ ← Only once (duplicate removed)
│   1005    │    Eve     │
└───────────┴────────────┘
```

**SQL Equivalent:**
```sql
SELECT StudentID, Name FROM CS_STUDENTS
UNION
SELECT StudentID, Name FROM EE_STUDENTS;
```

#### 2. Intersection (∩) - Common Tuples

**Notation:** R ∩ S

**Definition:** Tuples that appear in both R and S.

**Properties:**
- Commutative: R ∩ S = S ∩ R
- Associative
- R ∩ S = R − (R − S)

**Example:**

```
CS_STUDENTS ∩ EE_STUDENTS:
┌───────────┬────────────┐
│ StudentID │    Name    │
├───────────┼────────────┤
│   1003    │   Carol    │ ← Only common tuple
└───────────┴────────────┘
```

**SQL Equivalent:**
```sql
SELECT StudentID, Name FROM CS_STUDENTS
INTERSECT
SELECT StudentID, Name FROM EE_STUDENTS;
```

#### 3. Difference (−) - Set Difference

**Notation:** R − S (also written R \ S)

**Definition:** Tuples in R but not in S.

**Properties:**
- NOT commutative: R − S ≠ S − R
- NOT associative

**Example:**

```
CS_STUDENTS − EE_STUDENTS:
┌───────────┬────────────┐
│ StudentID │    Name    │
├───────────┼────────────┤
│   1001    │   Alice    │ ← In CS, not in EE
│   1005    │    Eve     │ ← In CS, not in EE
└───────────┴────────────┘
(Carol excluded because she's in both)

EE_STUDENTS − CS_STUDENTS:
┌───────────┬────────────┐
│ StudentID │    Name    │
├───────────┼────────────┤
│   1002    │    Bob     │ ← In EE, not in CS
└───────────┴────────────┘
```

**SQL Equivalent:**
```sql
SELECT StudentID, Name FROM CS_STUDENTS
EXCEPT  -- or MINUS in some databases
SELECT StudentID, Name FROM EE_STUDENTS;
```

### D. Cartesian Product and Joins

#### 1. Cartesian Product (×)

**Notation:** R × S

**Definition:** Combine every tuple in R with every tuple in S.

**Properties:**
- Result has attributes from both R and S
- Result has |R| × |S| tuples
- Usually followed by selection (expensive alone)

**Example:**

```
STUDENT (simplified):
┌───────────┬────────────┐
│ StudentID │    Name    │
├───────────┼────────────┤
│   1001    │   Alice    │
│   1002    │    Bob     │
└───────────┴────────────┘

COURSE (simplified):
┌──────────┬────────────────┐
│ CourseID │  CourseName    │
├──────────┼────────────────┤
│  CS101   │ Programming    │
│  CS201   │ Data Structure │
└──────────┴────────────────┘

STUDENT × COURSE:
┌───────────┬────────────┬──────────┬────────────────┐
│ StudentID │    Name    │ CourseID │  CourseName    │
├───────────┼────────────┼──────────┼────────────────┤
│   1001    │   Alice    │  CS101   │ Programming    │
│   1001    │   Alice    │  CS201   │ Data Structure │
│   1002    │    Bob     │  CS101   │ Programming    │
│   1002    │    Bob     │  CS201   │ Data Structure │
└───────────┴────────────┴──────────┴────────────────┘
(2 students × 2 courses = 4 tuples)
```

**SQL Equivalent:**
```sql
SELECT * FROM STUDENT, COURSE;  -- or
SELECT * FROM STUDENT CROSS JOIN COURSE;
```

#### 2. Theta Join (⋈)

**Notation:** R ⋈<sub>condition</sub> S

**Definition:** Cartesian product followed by selection.

**Formula:** R ⋈<sub>θ</sub> S = σ<sub>θ</sub>(R × S)

**Example:**

```
Find students and courses where StudentID < 1002:

STUDENT ⋈ StudentID<1002 COURSE
= σ StudentID<1002 (STUDENT × COURSE)

Output:
┌───────────┬────────────┬──────────┬────────────────┐
│ StudentID │    Name    │ CourseID │  CourseName    │
├───────────┼────────────┼──────────┼────────────────┤
│   1001    │   Alice    │  CS101   │ Programming    │
│   1001    │   Alice    │  CS201   │ Data Structure │
└───────────┴────────────┴──────────┴────────────────┘
```

#### 3. Equi-Join

**Definition:** Theta join where condition uses only equality (=).

**Example:**

```
STUDENT ⋈ STUDENT.StudentID = ENROLLMENT.StudentID ENROLLMENT

This joins students with their enrollments.
```

#### 4. Natural Join (⨝)

**Notation:** R ⨝ S

**Definition:** Equi-join on all common attributes, with duplicate columns removed.

**Steps:**
1. Find common attributes
2. Equi-join on those attributes
3. Remove duplicate columns

**Example:**

```
STUDENT:
┌───────────┬────────────┬──────────┐
│ StudentID │    Name    │  Major   │
├───────────┼────────────┼──────────┤
│   1001    │   Alice    │    CS    │
│   1002    │    Bob     │    EE    │
│   1003    │   Carol    │    CS    │
└───────────┴────────────┴──────────┘

ENROLLMENT:
┌───────────┬──────────┬───────┐
│ StudentID │ CourseID │ Grade │
├───────────┼──────────┼───────┤
│   1001    │   CS101  │   A   │
│   1001    │   CS201  │   B   │
│   1003    │   CS101  │   A   │
└───────────┴──────────┴───────┘

STUDENT ⨝ ENROLLMENT:
(Common attribute: StudentID)

┌───────────┬────────────┬──────────┬──────────┬───────┐
│ StudentID │    Name    │  Major   │ CourseID │ Grade │
├───────────┼────────────┼──────────┼──────────┼───────┤
│   1001    │   Alice    │    CS    │  CS101   │   A   │
│   1001    │   Alice    │    CS    │  CS201   │   B   │
│   1003    │   Carol    │    CS    │  CS101   │   A   │
└───────────┴────────────┴──────────┴──────────┴───────┘

Note: Bob (1002) not in result (no enrollments)
```

**SQL Equivalent:**
```sql
SELECT * FROM STUDENT NATURAL JOIN ENROLLMENT;
-- or explicitly
SELECT S.StudentID, S.Name, S.Major, E.CourseID, E.Grade
FROM STUDENT S JOIN ENROLLMENT E ON S.StudentID = E.StudentID;
```

#### 5. Outer Joins

**Definition:** Preserve tuples that don't match, filling with NULL.

**Types:**

**A. Left Outer Join (⟕):** R ⟕ S
- All tuples from R, matched tuples from S, NULLs for unmatched

```
STUDENT ⟕ ENROLLMENT:
┌───────────┬────────────┬──────────┬──────────┬───────┐
│ StudentID │    Name    │  Major   │ CourseID │ Grade │
├───────────┼────────────┼──────────┼──────────┼───────┤
│   1001    │   Alice    │    CS    │  CS101   │   A   │
│   1001    │   Alice    │    CS    │  CS201   │   B   │
│   1002    │    Bob     │    EE    │   NULL   │  NULL │ ← Preserved
│   1003    │   Carol    │    CS    │  CS101   │   A   │
└───────────┴────────────┴──────────┴──────────┴───────┘
```

**B. Right Outer Join (⟖):** R ⟖ S
- All tuples from S, matched tuples from R, NULLs for unmatched

**C. Full Outer Join (⟗):** R ⟗ S
- All tuples from both, NULLs where no match

**SQL Equivalent:**
```sql
SELECT * FROM STUDENT LEFT OUTER JOIN ENROLLMENT USING (StudentID);
SELECT * FROM STUDENT RIGHT OUTER JOIN ENROLLMENT USING (StudentID);
SELECT * FROM STUDENT FULL OUTER JOIN ENROLLMENT USING (StudentID);
```

#### 6. Semi-Join (⋉)

**Notation:** R ⋉<sub>condition</sub> S

**Definition:** Project on R's attributes after joining R and S.

**Formula:** R ⋉<sub>θ</sub> S = π<sub>R.attributes</sub>(R ⋈<sub>θ</sub> S)

**Use Case:** Find tuples in R that have matching tuples in S.

**Example:**

```
Find students who have enrolled in at least one course:

STUDENT ⋉ ENROLLMENT

┌───────────┬────────────┬──────────┐
│ StudentID │    Name    │  Major   │
├───────────┼────────────┼──────────┤
│   1001    │   Alice    │    CS    │ ← Has enrollments
│   1003    │   Carol    │    CS    │ ← Has enrollments
└───────────┴────────────┴──────────┘
(Bob not included - no enrollments)
```

**SQL Equivalent:**
```sql
SELECT S.* FROM STUDENT S WHERE EXISTS 
  (SELECT * FROM ENROLLMENT E WHERE E.StudentID = S.StudentID);
```

#### 7. Anti-Join (▷)

**Notation:** R ▷ S

**Definition:** Tuples in R that have NO matching tuples in S.

**Formula:** R ▷<sub>θ</sub> S = R − (R ⋉<sub>θ</sub> S)

**Example:**

```
Find students who have NOT enrolled in any course:

STUDENT ▷ ENROLLMENT

┌───────────┬────────────┬──────────┐
│ StudentID │    Name    │  Major   │
├───────────┼────────────┼──────────┤
│   1002    │    Bob     │    EE    │ ← No enrollments
└───────────┴────────────┴──────────┘
```

**SQL Equivalent:**
```sql
SELECT S.* FROM STUDENT S WHERE NOT EXISTS 
  (SELECT * FROM ENROLLMENT E WHERE E.StudentID = S.StudentID);
```

### E. Division (÷) - "For All" Queries

**Notation:** R ÷ S

**Definition:** Tuples in R that are associated with ALL tuples in S.

**Use Case:** "Find X that relates to ALL Y"

**Formula (Conceptual):**
```
R(A, B) ÷ S(B) = {a | ∀b ∈ S, (a,b) ∈ R}
```

**Example:**

```
Find students enrolled in ALL CS courses:

ENROLLMENT(StudentID, CourseID):
┌───────────┬──────────┐
│ StudentID │ CourseID │
├───────────┼──────────┤
│   1001    │  CS101   │
│   1001    │  CS201   │
│   1001    │  CS301   │
│   1003    │  CS101   │
│   1003    │  CS201   │
│   1003    │  CS301   │
│   1005    │  CS101   │
│   1005    │  CS201   │ ← Missing CS301
└───────────┴──────────┘

CS_COURSES(CourseID):
┌──────────┐
│ CourseID │
├──────────┤
│  CS101   │
│  CS201   │
│  CS301   │
└──────────┘

ENROLLMENT ÷ CS_COURSES:
┌───────────┐
│ StudentID │
├───────────┤
│   1001    │ ← Enrolled in all 3
│   1003    │ ← Enrolled in all 3
└───────────┘
(1005 not included - missing CS301)
```

**Division Algorithm:**
```
R(A, B) ÷ S(B):

1. T1 ← π A (R)                    (All A values)
2. T2 ← T1 × S                      (All possible (A,B) pairs)
3. T3 ← T2 − R                      (Missing pairs)
4. T4 ← π A (T3)                    (A values with missing pairs)
5. Result ← T1 − T4                 (A values without missing pairs)
```

**Example Walkthrough:**

```
Step 1: T1 = π StudentID (ENROLLMENT)
┌───────────┐
│ StudentID │
├───────────┤
│   1001    │
│   1003    │
│   1005    │
└───────────┘

Step 2: T2 = T1 × CS_COURSES
┌───────────┬──────────┐
│ StudentID │ CourseID │
├───────────┼──────────┤
│   1001    │  CS101   │
│   1001    │  CS201   │
│   1001    │  CS301   │
│   1003    │  CS101   │
│   1003    │  CS201   │
│   1003    │  CS301   │
│   1005    │  CS101   │
│   1005    │  CS201   │
│   1005    │  CS301   │ ← Should have this
└───────────┴──────────┘

Step 3: T3 = T2 − ENROLLMENT (Missing pairs)
┌───────────┬──────────┐
│ StudentID │ CourseID │
├───────────┼──────────┤
│   1005    │  CS301   │ ← 1005 missing CS301
└───────────┴──────────┘

Step 4: T4 = π StudentID (T3)
┌───────────┐
│ StudentID │
├───────────┤
│   1005    │ ← Students with missing courses
└───────────┘

Step 5: Result = T1 − T4
┌───────────┐
│ StudentID │
├───────────┤
│   1001    │ ← Has all courses
│   1003    │ ← Has all courses
└───────────┘
```

**SQL Equivalent:**
```sql
SELECT StudentID FROM ENROLLMENT E1
WHERE NOT EXISTS (
  SELECT * FROM CS_COURSES C
  WHERE NOT EXISTS (
    SELECT * FROM ENROLLMENT E2
    WHERE E2.StudentID = E1.StudentID AND E2.CourseID = C.CourseID
  )
);

-- Alternative using division logic
SELECT DISTINCT E1.StudentID
FROM ENROLLMENT E1
WHERE NOT EXISTS (
  SELECT C.CourseID FROM CS_COURSES C
  EXCEPT
  SELECT E2.CourseID FROM ENROLLMENT E2 WHERE E2.StudentID = E1.StudentID
);
```

### F. Aggregate Functions and Grouping

While not part of pure relational algebra, extended relational algebra includes:

**Aggregate Functions:** COUNT, SUM, AVG, MIN, MAX

**Notation:** G<sub>grouping_attrs</sub>(aggregate_list)(R)

**Example:**

```
G Major (COUNT(StudentID) AS Count, AVG(GPA) AS AvgGPA) (STUDENT)

Output:
┌──────────┬───────┬────────┐
│  Major   │ Count │ AvgGPA │
├──────────┼───────┼────────┤
│    CS    │   3   │  3.80  │
│    EE    │   1   │  3.50  │
│   MATH   │   1   │  3.60  │
└──────────┴───────┴────────┘
```

## 5. Definitions & Key Terminology

| Term | Symbol | Definition |
| :--- | :---: | :--- |
| **Selection** | σ | Filter rows based on condition |
| **Projection** | π | Select specific columns, remove duplicates |
| **Rename** | ρ | Change relation/attribute names |
| **Union** | ∪ | Tuples in R or S or both |
| **Intersection** | ∩ | Tuples in both R and S |
| **Difference** | − | Tuples in R but not in S |
| **Cartesian Product** | × | All combinations of R and S tuples |
| **Theta Join** | ⋈<sub>θ</sub> | Cartesian product + selection |
| **Equi-Join** | ⋈<sub>=</sub> | Theta join with = condition only |
| **Natural Join** | ⨝ | Equi-join on common attributes |
| **Left Outer Join** | ⟕ | Preserve all from left relation |
| **Right Outer Join** | ⟖ | Preserve all from right relation |
| **Full Outer Join** | ⟗ | Preserve all from both relations |
| **Semi-Join** | ⋉ | Project R after join with S |
| **Anti-Join** | ▷ | Tuples in R with no match in S |
| **Division** | ÷ | "For all" queries |
| **Union Compatible** | - | Same schema (arity and domains) |
| **Closure Property** | - | Result of operation is a relation |

## 6. Visual Learning 🎨

### 📊 Operator Classification

```
RELATIONAL ALGEBRA OPERATORS
│
├── UNARY (Single Relation)
│   ├── Selection (σ) - Filter rows
│   ├── Projection (π) - Select columns
│   └── Rename (ρ) - Rename relation/attributes
│
├── BINARY - SET OPERATIONS
│   ├── Union (∪) - R or S
│   ├── Intersection (∩) - R and S
│   └── Difference (−) - R but not S
│
├── BINARY - JOINS
│   ├── Cartesian Product (×) - All combinations
│   ├── Theta Join (⋈θ) - Product + condition
│   ├── Equi-Join - Theta with = only
│   ├── Natural Join (⨝) - Equi-join on common attrs
│   ├── Outer Joins (⟕, ⟖, ⟗) - Preserve unmatched
│   ├── Semi-Join (⋉) - R tuples matching S
│   └── Anti-Join (▷) - R tuples not matching S
│
└── SPECIAL
    └── Division (÷) - "For all" queries
```

### 📊 Table 1: Operation Complexity

| Operation | Filters | Output Size | Cost (Typical) |
| :--- | :--- | :--- | :--- |
| **Selection** | Rows | ≤ \|R\| | O(\|R\|) linear scan |
| **Projection** | Columns | ≤ \|R\| | O(\|R\|) + dedup cost |
| **Union** | None | ≤ \|R\|+\|S\| | O(\|R\|+\|S\|) |
| **Intersection** | Both | ≤ min(\|R\|,\|S\|) | O(\|R\|×\|S\|) naive |
| **Difference** | R only | ≤ \|R\| | O(\|R\|×\|S\|) naive |
| **Cartesian Prod** | None | \|R\|×\|S\| | O(\|R\|×\|S\|) expensive |
| **Natural Join** | Matching | Varies | O(\|R\|×\|S\|) naive, better with index |
| **Division** | Complex | ≤ \|π<sub>A</sub>(R)\| | O(\|R\|×\|S\|) |

### 📊 Table 2: Join Comparison

| Join Type | Preserves Unmatched | Condition | Duplicate Columns |
| :--- | :---: | :--- | :---: |
| **Theta Join** | No | Any (θ) | Yes |
| **Equi-Join** | No | = only | Yes |
| **Natural Join** | No | = on common attrs | No |
| **Left Outer** | Left side | = on common attrs | No |
| **Right Outer** | Right side | = on common attrs | No |
| **Full Outer** | Both sides | = on common attrs | No |

### 📊 Table 3: Equivalence Rules (Optimization)

| Rule | Description |
| :--- | :--- |
| **Cascade Selection** | σ<sub>c1</sub>(σ<sub>c2</sub>(R)) = σ<sub>c1 ∧ c2</sub>(R) |
| **Commutative Selection** | σ<sub>c1</sub>(σ<sub>c2</sub>(R)) = σ<sub>c2</sub>(σ<sub>c1</sub>(R)) |
| **Cascade Projection** | π<sub>L1</sub>(π<sub>L2</sub>(R)) = π<sub>L1</sub>(R) if L1 ⊆ L2 |
| **Commutative Join** | R ⨝ S = S ⨝ R |
| **Associative Join** | (R ⨝ S) ⨝ T = R ⨝ (S ⨝ T) |
| **Selection Push** | σ<sub>c</sub>(R ⨝ S) = σ<sub>c</sub>(R) ⨝ S (if c uses only R) |
| **Projection Push** | π<sub>L</sub>(R ⨝<sub>c</sub> S) = π<sub>L</sub>(π<sub>L1</sub>(R) ⨝<sub>c</sub> π<sub>L2</sub>(S)) |

## 7. Solved Examples

### Example 1: Basic Selection and Projection

**Problem:** Find names of CS students with GPA > 3.7.

**Solution:**

```
Step 1: Select CS students with GPA > 3.7
R1 = σ Major='CS' ∧ GPA>3.7 (STUDENT)

Step 2: Project Name
Result = π Name (R1)

Combined:
π Name (σ Major='CS' ∧ GPA>3.7 (STUDENT))

Output:
┌────────────┐
│    Name    │
├────────────┤
│   Alice    │
│   Carol    │
└────────────┘
```

**SQL:**
```sql
SELECT Name FROM STUDENT WHERE Major='CS' AND GPA>3.7;
```

---

### Example 2: Natural Join

**Problem:** List student names with their enrolled course names.

**Solution:**

```
Step 1: Join STUDENT with ENROLLMENT
R1 = STUDENT ⨝ ENROLLMENT

Step 2: Join result with COURSE
R2 = R1 ⨝ COURSE

Step 3: Project Name and CourseName
Result = π Name, CourseName (R2)

Combined:
π Name, CourseName (STUDENT ⨝ ENROLLMENT ⨝ COURSE)

Output:
┌────────────┬────────────────┐
│    Name    │  CourseName    │
├────────────┼────────────────┤
│   Alice    │ Programming    │
│   Alice    │ Data Structure │
│    Bob     │ Circuits       │
│   Carol    │ Programming    │
│   Carol    │ Data Structure │
│    Dave    │ Calculus       │
└────────────┴────────────────┘
```

**SQL:**
```sql
SELECT S.Name, C.CourseName
FROM STUDENT S
JOIN ENROLLMENT E ON S.StudentID = E.StudentID
JOIN COURSE C ON E.CourseID = C.CourseID;
```

---

### Example 3: Set Difference

**Problem:** Find students who are in CS major but have NOT enrolled in any course.

**Solution:**

```
Step 1: Get CS students
R1 = π StudentID (σ Major='CS' (STUDENT))
Result: {1001, 1003, 1005}

Step 2: Get students with enrollments
R2 = π StudentID (ENROLLMENT)
Result: {1001, 1002, 1003, 1004}

Step 3: Difference
R3 = R1 − R2
Result: {1005} (assuming Eve hasn't enrolled)

Step 4: Join with STUDENT to get name
Result = π Name (STUDENT ⨝ R3)

Combined:
π Name (STUDENT ⨝ (
  π StudentID (σ Major='CS' (STUDENT)) − π StudentID (ENROLLMENT)
))
```

**SQL:**
```sql
SELECT Name FROM STUDENT
WHERE Major='CS' AND StudentID NOT IN (SELECT StudentID FROM ENROLLMENT);
```

---

### Example 4: Division Operation

**Problem:** Find students enrolled in ALL CS courses (CS101, CS201, CS301).

**Solution:**

```
Given:
ENROLLMENT(StudentID, CourseID)
CS_COURSES(CourseID) = {CS101, CS201, CS301}

ENROLLMENT ÷ CS_COURSES

Algorithm:
1. T1 = π StudentID (ENROLLMENT)
2. T2 = T1 × CS_COURSES
3. T3 = T2 − ENROLLMENT  (missing pairs)
4. T4 = π StudentID (T3)  (students with missing courses)
5. Result = T1 − T4

Output: Students enrolled in all 3 CS courses
```

**SQL:**
```sql
SELECT E.StudentID
FROM ENROLLMENT E
WHERE NOT EXISTS (
  SELECT C.CourseID
  FROM CS_COURSES C
  WHERE NOT EXISTS (
    SELECT * FROM ENROLLMENT E2
    WHERE E2.StudentID = E.StudentID AND E2.CourseID = C.CourseID
  )
);
```

---

### Example 5: Complex Query with Multiple Operations

**Problem:** Find names of students who:
1. Are CS majors
2. Have GPA > 3.5
3. Enrolled in at least one course taught by a specific professor (Prof. Smith)

**Solution:**

```
Assuming TEACHES(ProfessorID, CourseID) relation exists
and PROFESSOR(ProfessorID, Name) relation exists

Step 1: Find courses taught by Prof. Smith
R1 = π CourseID (σ Name='Smith' (PROFESSOR ⨝ TEACHES))

Step 2: Find students enrolled in those courses
R2 = π StudentID (ENROLLMENT ⨝ R1)

Step 3: Find CS students with GPA > 3.5
R3 = π StudentID (σ Major='CS' ∧ GPA>3.5 (STUDENT))

Step 4: Intersection (students meeting all criteria)
R4 = R2 ∩ R3

Step 5: Get names
Result = π Name (STUDENT ⨝ R4)

Combined Query:
π Name (STUDENT ⨝ (
  π StudentID (ENROLLMENT ⨝ 
    π CourseID (σ Name='Smith' (PROFESSOR ⨝ TEACHES))
  ) ∩ 
  π StudentID (σ Major='CS' ∧ GPA>3.5 (STUDENT))
))
```

**SQL:**
```sql
SELECT DISTINCT S.Name
FROM STUDENT S
JOIN ENROLLMENT E ON S.StudentID = E.StudentID
JOIN TEACHES T ON E.CourseID = T.CourseID
JOIN PROFESSOR P ON T.ProfessorID = P.ProfessorID
WHERE S.Major='CS' AND S.GPA>3.5 AND P.Name='Smith';
```

---

### Example 6: Outer Join

**Problem:** List ALL students with their enrollments. Include students without enrollments.

**Solution:**

```
STUDENT ⟕ ENROLLMENT

Output:
┌───────────┬────────────┬──────────┬────────┬──────────┬───────┐
│ StudentID │    Name    │  Major   │   GPA  │ CourseID │ Grade │
├───────────┼────────────┼──────────┼────────┼──────────┼───────┤
│   1001    │   Alice    │    CS    │  3.8   │  CS101   │   A   │
│   1001    │   Alice    │    CS    │  3.8   │  CS201   │   B   │
│   1002    │    Bob     │    EE    │  3.5   │  EE101   │   A   │
│   1003    │   Carol    │    CS    │  3.9   │  CS101   │   A   │
│   1003    │   Carol    │    CS    │  3.9   │  CS201   │   A   │
│   1004    │    Dave    │   MATH   │  3.6   │ MATH101  │   B   │
│   1005    │    Eve     │    CS    │  3.7   │   NULL   │  NULL │ ← No enrollments
└───────────┴────────────┴──────────┴────────┴──────────┴───────┘
```

**SQL:**
```sql
SELECT S.*, E.CourseID, E.Grade
FROM STUDENT S LEFT OUTER JOIN ENROLLMENT E ON S.StudentID = E.StudentID;
```

---

### Example 7: Semi-Join

**Problem:** Find students who have enrolled in at least one course (just student info, not course details).

**Solution:**

```
STUDENT ⋉ ENROLLMENT

= π STUDENT.* (STUDENT ⨝ ENROLLMENT)

Output:
┌───────────┬────────────┬──────────┬────────┐
│ StudentID │    Name    │  Major   │   GPA  │
├───────────┼────────────┼──────────┼────────┤
│   1001    │   Alice    │    CS    │  3.8   │
│   1002    │    Bob     │    EE    │  3.5   │
│   1003    │   Carol    │    CS    │  3.9   │
│   1004    │    Dave    │   MATH   │  3.6   │
└───────────┴────────────┴──────────┴────────┘
(1005 Eve excluded - no enrollments)
```

**SQL:**
```sql
SELECT DISTINCT S.* FROM STUDENT S
WHERE EXISTS (SELECT * FROM ENROLLMENT E WHERE E.StudentID = S.StudentID);
```

---

### Example 8: Query Optimization

**Problem:** Optimize the following query:

```
π Name (σ Major='CS' (STUDENT × COURSE))
```

**Analysis:**
- Cartesian product creates |STUDENT| × |COURSE| tuples (expensive!)
- Selection filters AFTER creating huge intermediate result
- Projection at the end

**Optimization:**

**Step 1: Push Selection**
```
π Name (σ Major='CS' (STUDENT) × COURSE)
```
Reduces STUDENT before Cartesian product.

**Step 2: Identify Unnecessary Join**
```
The query actually doesn't need COURSE at all!
It just needs CS students' names.

Optimized:
π Name (σ Major='CS' (STUDENT))
```

**Comparison:**
- Original: |STUDENT| × |COURSE| intermediate tuples
- Optimized: |STUDENT| tuples only
- If STUDENT has 1000 rows, COURSE has 500 rows:
  - Original: 1000 × 500 = 500,000 tuples
  - Optimized: 1000 tuples (500× reduction!)

## 8. Practice Questions

### Basic Level

1. What is relational algebra? How is it different from SQL?
2. Define selection and projection operations. Give examples.
3. What is union compatibility? Why is it required for set operations?
4. Explain Cartesian product with an example.
5. What is the difference between Theta join and Equi-join?
6. Define natural join. How is it different from equi-join?
7. What is the closure property in relational algebra?
8. Explain the rename operation and its use cases.
9. What is a left outer join? When is it useful?
10. Define the division operation and provide a real-world scenario.

### Intermediate Level

11. Express: "Find students enrolled in CS101" using relational algebra.
12. Write a relational algebra query for: "Find courses with no enrollments."
13. Using division: "Find students enrolled in all courses offered by CS department."
14. Express: "Find students who enrolled in CS101 but not CS201."
15. Write: "Find pairs of students with the same major" (self-join).
16. Optimize: π Name (σ Dept='CS' (STUDENT × ENROLLMENT))
17. Express: "Find students with GPA higher than the average GPA."
18. Write: "Find courses taken by both Alice and Bob."
19. Using relational algebra: "Find students enrolled in exactly 2 courses."
20. Express: "Find departments with more than 5 students."

### Advanced Level

21. Prove: σ<sub>c1</sub>(σ<sub>c2</sub>(R)) = σ<sub>c1 ∧ c2</sub>(R) using formal semantics.
22. Show that: R ⨝ S = π<sub>R.* , S.*</sub>(σ<sub>R.common=S.common</sub>(R × S))
23. Design query: "Find students enrolled in all courses required for CS major."
24. Optimize multi-join query: STUDENT ⨝ ENROLLMENT ⨝ COURSE ⨝ DEPARTMENT
25. Express: "Find students who took courses from at least 3 different departments."

## 9. Common Misconceptions

### ❌ Misconception 1: "Selection and Projection are the same"
**✅ Reality:** Selection filters ROWS (horizontal), Projection filters COLUMNS (vertical).

### ❌ Misconception 2: "Natural join always produces correct results"
**✅ Reality:** Natural join joins on ALL common attributes, which may not be intended. Be careful with attribute naming.

### ❌ Misconception 3: "Cartesian product is useless"
**✅ Reality:** While expensive alone, it's fundamental. Joins are Cartesian product + selection. Understanding it helps optimize queries.

### ❌ Misconception 4: "Division is just the opposite of Cartesian product"
**✅ Reality:** Division answers "for all" queries. It finds tuples related to ALL tuples in another relation.

### ❌ Misconception 5: "Relational algebra and SQL are identical"
**✅ Reality:** SQL is based on relational algebra but adds features (aggregation, NULLs, duplicates). Relational algebra is purely set-based.

### ❌ Misconception 6: "Outer joins can be expressed with basic operations"
**✅ Reality:** Outer joins require extended algebra (or NULL handling) and cannot be expressed using only basic relational algebra operations.

### ❌ Misconception 7: "Pushing selections always improves performance"
**✅ Reality:** While generally true, pushing selections past expensive joins is most beneficial. Context matters.

## 10. Quick Revision Notes

### Operator Cheat Sheet

**UNARY:**
- **σ** (sigma): SELECT rows → σ<sub>GPA>3.5</sub>(STUDENT)
- **π** (pi): PROJECT columns → π<sub>Name,Major</sub>(STUDENT)
- **ρ** (rho): RENAME → ρ<sub>S</sub>(STUDENT)

**SET OPS (Union Compatible Required):**
- **∪**: UNION → R ∪ S
- **∩**: INTERSECTION → R ∩ S
- **−**: DIFFERENCE → R − S

**JOINS:**
- **×**: Cartesian Product → R × S
- **⋈<sub>θ</sub>**: Theta Join → R ⋈<sub>A<B</sub> S
- **⨝**: Natural Join → R ⨝ S
- **⟕, ⟖, ⟗**: Outer Joins → R ⟕ S
- **⋉**: Semi-Join → R ⋉ S
- **▷**: Anti-Join → R ▷ S

**SPECIAL:**
- **÷**: DIVISION → R ÷ S ("for all")

### Optimization Rules

1. **Push selections down**: Apply early to reduce intermediate size
2. **Push projections down**: Eliminate unneeded columns early
3. **Replace Cartesian + Selection with Join**
4. **Use indexes for selections**
5. **Join smaller relations first**
6. **Combine cascaded selections**: σ<sub>c1</sub>(σ<sub>c2</sub>(R)) = σ<sub>c1∧c2</sub>(R)

### When to Use What

| Query Requirement | Operation |
| :--- | :--- |
| Filter rows | Selection (σ) |
| Select specific columns | Projection (π) |
| Combine two queries (OR) | Union (∪) |
| Common to both (AND) | Intersection (∩) |
| In first but not second | Difference (−) |
| Combine related data | Join (⨝) |
| Include unmatched | Outer Join (⟕, ⟖, ⟗) |
| Check existence | Semi-Join (⋉) |
| Check non-existence | Anti-Join (▷) |
| "For all" queries | Division (÷) |

## 11. Further Reading

### Advanced Topics

1. **Query Optimization:**
   - Heuristic optimization
   - Cost-based optimization
   - Query execution plans

2. **Extended Relational Algebra:**
   - Aggregate functions (SUM, AVG, COUNT)
   - Grouping (GROUP BY)
   - Sorting (ORDER BY)
   - Recursive queries

3. **Relational Calculus:**
   - Tuple Relational Calculus
   - Domain Relational Calculus
   - Equivalence with Relational Algebra

4. **Implementation:**
   - Physical operators
   - Iterator model
   - Join algorithms (Nested Loop, Hash, Sort-Merge)

5. **SQL vs Relational Algebra:**
   - Bag semantics vs set semantics
   - NULL handling
   - Duplicate preservation

---

**End of Chapter 10**
