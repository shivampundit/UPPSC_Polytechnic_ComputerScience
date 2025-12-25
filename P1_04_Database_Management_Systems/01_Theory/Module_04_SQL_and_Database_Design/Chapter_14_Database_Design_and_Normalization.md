# Chapter 14: Database Design and Normalization

## 1. Chapter Objective
To master database normalization—the process of organizing database schema to minimize redundancy and dependency anomalies. Understand functional dependencies, normal forms (1NF through BCNF), decomposition strategies, and when to denormalize for performance.

## 2. Syllabus Coverage
* **Topic:** Database Design and Normalization
* **Module:** 04 (SQL and Database Design)
* **Key Areas:** Functional Dependencies, Armstrong's Axioms, Normal Forms (1NF-BCNF), Decomposition, Lossless Join, Dependency Preservation

## 3. Conceptual Introduction
Database normalization is a systematic approach to designing relational database schemas that eliminate redundancy and prevent data anomalies. It's based on the theory of functional dependencies and progressive refinement through normal forms.

* **The Big Picture:** Normalization is like organizing a messy closet—you separate items by category, eliminate duplicates, and create a system where everything has its proper place. A well-normalized database is easier to maintain, less prone to errors, and more efficient for most operations.

* **Real-World Analogy:** Imagine a library catalog system. Instead of writing the author's biography in every book entry (redundancy), you maintain a separate AUTHORS table and reference it. This way, updating an author's information requires changing just one record, not hundreds of book entries.

## 4. Core Theory Explanation

### A. Functional Dependencies (FDs)

#### 1. Definition

**Functional Dependency:** A constraint between two sets of attributes.

**Notation:** X → Y (read: "X determines Y" or "Y is functionally dependent on X")

**Meaning:** For any two tuples t1 and t2, if t1[X] = t2[X], then t1[Y] = t2[Y].

In simple terms: Knowing X allows you to uniquely determine Y.

**Example:**

```
STUDENT Table:
┌───────────┬─────────┬────────────┬──────────┐
│ StudentID │  Name   │   Major    │   GPA    │
├───────────┼─────────┼────────────┼──────────┤
│   1001    │  Alice  │     CS     │   3.8    │
│   1002    │   Bob   │     EE     │   3.5    │
│   1003    │  Carol  │     CS     │   3.9    │
└───────────┴─────────┴────────────┴──────────┘

Functional Dependencies:
StudentID → Name       (StudentID determines Name)
StudentID → Major      (StudentID determines Major)
StudentID → GPA        (StudentID determines GPA)
StudentID → Name, Major, GPA  (StudentID determines all attributes)

Invalid:
Major → StudentID      (Many students can have same major)
Name → StudentID       (Multiple students might have same name)
```

#### 2. Types of Functional Dependencies

**A. Trivial FD:**
- Right side (Y) is a subset of left side (X)
- Always true for any relation
- Example: {StudentID, Name} → StudentID (trivial, useless)

**B. Non-Trivial FD:**
- At least one attribute in Y is not in X
- Example: StudentID → Name (non-trivial, meaningful)

**C. Completely Non-Trivial FD:**
- No attribute in Y is in X
- Example: StudentID → Name, Major

**D. Partial Dependency:**
- Non-prime attribute depends on part of a candidate key
- Example: {StudentID, CourseID} → StudentName (StudentName depends only on StudentID, not the full key)

**E. Transitive Dependency:**
- X → Y and Y → Z, so X → Z (indirect)
- Example: StudentID → Major, Major → DeptBuilding, so StudentID → DeptBuilding

**F. Full Functional Dependency:**
- Y is fully dependent on X (not on any proper subset of X)
- Example: {StudentID, CourseID} → Grade (Grade depends on both, not just one)

#### 3. Armstrong's Axioms

**Sound and Complete** rules for deriving functional dependencies.

**Primary Rules:**

**1. Reflexivity (Trivial Rule):**
```
If Y ⊆ X, then X → Y

Example:
{StudentID, Name} → StudentID
{StudentID, Name} → Name
{StudentID, Name} → {StudentID, Name}
```

**2. Augmentation:**
```
If X → Y, then XZ → YZ

Example:
StudentID → Name
Then: {StudentID, CourseID} → {Name, CourseID}
(Adding CourseID to both sides)
```

**3. Transitivity:**
```
If X → Y and Y → Z, then X → Z

Example:
StudentID → Major
Major → DeptBuilding
Therefore: StudentID → DeptBuilding
```

**Derived Rules (Secondary):**

**4. Union:**
```
If X → Y and X → Z, then X → YZ

Example:
StudentID → Name
StudentID → Major
Therefore: StudentID → {Name, Major}
```

**5. Decomposition:**
```
If X → YZ, then X → Y and X → Z

Example:
StudentID → {Name, Major}
Therefore: StudentID → Name AND StudentID → Major
```

**6. Pseudotransitivity:**
```
If X → Y and YZ → W, then XZ → W

Example:
StudentID → Major
{Major, Year} → Advisor
Therefore: {StudentID, Year} → Advisor
```

#### 4. Attribute Closure (X⁺)

**Definition:** The set of all attributes functionally determined by X.

**Algorithm:**
```
Input: Set of FDs F, Attribute set X
Output: X⁺ (closure of X)

1. X⁺ = X
2. Repeat until X⁺ doesn't change:
   For each FD Y → Z in F:
     If Y ⊆ X⁺:
       X⁺ = X⁺ ∪ Z
3. Return X⁺
```

**Example:**

```
Relation: R(A, B, C, D, E)
FDs: 
  A → B
  B → C
  CD → E

Find: A⁺ (closure of A)

Step 1: A⁺ = {A}
Step 2: 
  - Check A → B: A ⊆ {A} ✓ → A⁺ = {A, B}
  - Check B → C: B ⊆ {A, B} ✓ → A⁺ = {A, B, C}
  - Check CD → E: CD ⊄ {A, B, C} ✗
Step 3: A⁺ = {A, B, C}

Result: A⁺ = {A, B, C}
```

**Uses of Attribute Closure:**

**1. Check if X → Y holds:**
```
X → Y holds if Y ⊆ X⁺

Example: Does A → C hold?
A⁺ = {A, B, C}
C ⊆ {A, B, C} ✓ → Yes, A → C holds
```

**2. Find candidate keys:**
```
X is a superkey if X⁺ = all attributes
X is a candidate key if X is minimal superkey

Example: Is A a superkey?
A⁺ = {A, B, C}
All attributes = {A, B, C, D, E}
A⁺ ≠ all attributes → A is NOT a superkey
```

#### 5. Keys

**Superkey:** Attribute set that uniquely identifies tuples (X⁺ = all attributes).

**Candidate Key:** Minimal superkey (no proper subset is a superkey).

**Primary Key:** Chosen candidate key.

**Prime Attribute:** Attribute that is part of any candidate key.

**Non-Prime Attribute:** Attribute that is not part of any candidate key.

**Example:**

```
Relation: STUDENT(StudentID, SSN, Email, Name, Major)

FDs:
StudentID → SSN, Email, Name, Major
SSN → StudentID, Email, Name, Major
Email → StudentID, SSN, Name, Major

Superkeys: {StudentID}, {SSN}, {Email}, {StudentID, SSN}, {StudentID, Email}, ...
Candidate Keys: {StudentID}, {SSN}, {Email} (all are minimal)
Primary Key: {StudentID} (chosen)
Prime Attributes: StudentID, SSN, Email
Non-Prime Attributes: Name, Major
```

**Algorithm to Find Candidate Keys:**

```
1. Find attributes that appear only on left side of FDs
   → Must be in every candidate key
2. Find attributes that appear only on right side
   → Cannot be in any candidate key
3. Find attributes that appear on both sides
   → May or may not be in candidate keys
4. Compute closure of combinations starting with step 1 attributes
5. Minimal sets with full closure are candidate keys
```

**Example:**

```
R(A, B, C, D, E)
FDs: A → BC, B → D, C → E

Left-only: A (must be in keys)
Right-only: D, E (cannot be in keys)
Both sides: B, C

Candidate keys containing A:
- A⁺ = {A, B, C, D, E} = all attributes ✓
- A is minimal ✓

Candidate Key: {A}
```

### B. Normal Forms

#### 1. First Normal Form (1NF)

**Definition:** Eliminate multi-valued attributes and nested relations. All attributes must be atomic (indivisible).

**Requirements:**
- Each column contains atomic values
- No repeating groups
- Each row is unique (has a primary key)

**Violation Example:**

```
BAD (Not in 1NF):
┌───────────┬─────────┬──────────────────────────┐
│ StudentID │  Name   │     PhoneNumbers         │
├───────────┼─────────┼──────────────────────────┤
│   1001    │  Alice  │ 555-1234, 555-5678       │ ← Multi-valued
│   1002    │   Bob   │ 555-9999                 │
└───────────┴─────────┴──────────────────────────┘

GOOD (1NF):
┌───────────┬─────────┬──────────────┐
│ StudentID │  Name   │ PhoneNumber  │
├───────────┼─────────┼──────────────┤
│   1001    │  Alice  │  555-1234    │
│   1001    │  Alice  │  555-5678    │
│   1002    │   Bob   │  555-9999    │
└───────────┴─────────┴──────────────┘
PK: (StudentID, PhoneNumber)
```

**Another Violation Example:**

```
BAD (Composite Attribute):
┌───────────┬──────────────────────────────┐
│ StudentID │       FullAddress            │
├───────────┼──────────────────────────────┤
│   1001    │ 123 Main St, Boston, MA      │
└───────────┴──────────────────────────────┘

GOOD (Atomic):
┌───────────┬────────────┬─────────┬───────┬──────┐
│ StudentID │   Street   │  City   │ State │ Zip  │
├───────────┼────────────┼─────────┼───────┼──────┤
│   1001    │ 123 Main St│ Boston  │  MA   │02101 │
└───────────┴────────────┴─────────┴───────┴──────┘
```

#### 2. Second Normal Form (2NF)

**Definition:** 1NF + No partial dependencies (non-prime attributes fully depend on the entire candidate key).

**Requirements:**
- Must be in 1NF
- No non-prime attribute should depend on a proper subset of any candidate key

**Applies only to tables with composite keys.**

**Violation Example:**

```
ENROLLMENT (Not in 2NF):
┌───────────┬──────────┬─────────────┬──────────────┬───────┐
│ StudentID │ CourseID │ StudentName │  CourseName  │ Grade │
└───────────┴──────────┴─────────────┴──────────────┴───────┘
PK: (StudentID, CourseID)

FDs:
{StudentID, CourseID} → Grade         (Full dependency ✓)
StudentID → StudentName               (Partial dependency ✗)
CourseID → CourseName                 (Partial dependency ✗)

Problems:
- StudentName depends only on StudentID (not full key)
- CourseName depends only on CourseID (not full key)
```

**Anomalies:**

```
┌───────────┬──────────┬─────────────┬──────────────┬───────┐
│ StudentID │ CourseID │ StudentName │  CourseName  │ Grade │
├───────────┼──────────┼─────────────┼──────────────┼───────┤
│   1001    │  CS101   │    Alice    │ Programming  │   A   │
│   1001    │  CS201   │    Alice    │ DataStruct   │   B   │
│   1002    │  CS101   │     Bob     │ Programming  │   B   │
└───────────┴──────────┴─────────────┴──────────────┴───────┘

UPDATE Anomaly: To change Alice's name, must update multiple rows
INSERT Anomaly: Cannot insert student without enrollment
DELETE Anomaly: Deleting last enrollment loses student info
```

**Normalization to 2NF:**

```
Decompose into 3 tables:

STUDENT:
┌───────────┬─────────────┐
│ StudentID │ StudentName │
├───────────┼─────────────┤
│   1001    │    Alice    │
│   1002    │     Bob     │
└───────────┴─────────────┘
PK: StudentID

COURSE:
┌──────────┬──────────────┐
│ CourseID │  CourseName  │
├──────────┼──────────────┤
│  CS101   │ Programming  │
│  CS201   │ DataStruct   │
└──────────┴──────────────┘
PK: CourseID

ENROLLMENT:
┌───────────┬──────────┬───────┐
│ StudentID │ CourseID │ Grade │
├───────────┼──────────┼───────┤
│   1001    │  CS101   │   A   │
│   1001    │  CS201   │   B   │
│   1002    │  CS101   │   B   │
└───────────┴──────────┴───────┘
PK: (StudentID, CourseID)
FK: StudentID → STUDENT
FK: CourseID → COURSE

Now in 2NF: No partial dependencies!
```

#### 3. Third Normal Form (3NF)

**Definition:** 2NF + No transitive dependencies (non-prime attributes do not depend on other non-prime attributes).

**Requirements:**
- Must be in 2NF
- For every non-trivial FD X → A:
  - Either X is a superkey, OR
  - A is a prime attribute

**Violation Example:**

```
STUDENT (Not in 3NF):
┌───────────┬─────────┬──────────┬──────────────┐
│ StudentID │  Name   │   Major  │ DeptBuilding │
└───────────┴─────────┴──────────┴──────────────┘
PK: StudentID

FDs:
StudentID → Name, Major, DeptBuilding
Major → DeptBuilding                    (Transitive ✗)

Transitive Dependency:
StudentID → Major → DeptBuilding
Therefore: StudentID → DeptBuilding (indirect)

Problem: DeptBuilding depends on Major, not directly on StudentID
```

**Anomalies:**

```
┌───────────┬─────────┬──────┬──────────────┐
│ StudentID │  Name   │Major │ DeptBuilding │
├───────────┼─────────┼──────┼──────────────┤
│   1001    │  Alice  │  CS  │  Engineering │
│   1002    │   Bob   │  CS  │  Engineering │
│   1003    │  Carol  │  EE  │  Engineering │
│   1004    │   Dave  │ MATH │   Science    │
└───────────┴─────────┴──────┴──────────────┘

UPDATE Anomaly: Change CS building → update multiple rows
INSERT Anomaly: Cannot add new major without students
DELETE Anomaly: Delete last CS student → lose CS building info
```

**Normalization to 3NF:**

```
STUDENT:
┌───────────┬─────────┬──────────┐
│ StudentID │  Name   │   Major  │
├───────────┼─────────┼──────────┤
│   1001    │  Alice  │    CS    │
│   1002    │   Bob   │    CS    │
│   1003    │  Carol  │    EE    │
│   1004    │   Dave  │   MATH   │
└───────────┴─────────┴──────────┘
PK: StudentID
FK: Major → DEPARTMENT

DEPARTMENT:
┌──────────┬──────────────┐
│   Major  │ DeptBuilding │
├──────────┼──────────────┤
│    CS    │  Engineering │
│    EE    │  Engineering │
│   MATH   │   Science    │
└──────────┴──────────────┘
PK: Major

Now in 3NF: No transitive dependencies!
```

#### 4. Boyce-Codd Normal Form (BCNF)

**Definition:** Stricter version of 3NF. For every non-trivial FD X → Y, X must be a superkey.

**Requirements:**
- For every FD X → A (where A is not in X):
  - X must be a superkey

**Difference from 3NF:**
- 3NF allows FDs where determinant is not a superkey IF dependent is prime attribute
- BCNF does not allow this exception

**Violation Example:**

```
COURSE_INSTRUCTOR (In 3NF but not BCNF):
┌──────────┬────────────┬──────────────┐
│ CourseID │ Instructor │   Room       │
└──────────┴────────────┴──────────────┘

Constraints:
- Each course can have multiple instructors
- Each instructor teaches in one specific room
- Multiple instructors can teach same course in different rooms

FDs:
{CourseID, Instructor} → Room  (Full dependency ✓)
Instructor → Room              (Not a superkey! ✗)

Candidate Key: {CourseID, Instructor}
Prime Attributes: CourseID, Instructor
Non-Prime Attributes: Room

3NF Check:
- For FD "Instructor → Room":
  - Instructor is not a superkey
  - But Room is non-prime
  - Violates 3NF? No, because this FD doesn't involve non-prime → non-prime
  
Actually in 3NF but NOT in BCNF!

BCNF Check:
- For FD "Instructor → Room":
  - Instructor is not a superkey
  - Violates BCNF ✗
```

**Data:**

```
┌──────────┬────────────┬──────────┐
│ CourseID │ Instructor │   Room   │
├──────────┼────────────┼──────────┤
│  CS101   │  Dr. Smith │   E301   │
│  CS101   │  Dr. Jones │   E302   │
│  CS201   │  Dr. Smith │   E301   │ ← Same instructor, same room
│  EE101   │  Dr. Brown │   E401   │
└──────────┴────────────┴──────────┘

UPDATE Anomaly: Change Dr. Smith's room → multiple updates
INSERT Anomaly: Cannot record Dr. Smith's room without a course
DELETE Anomaly: Delete CS201 → lose Dr. Smith's room info
```

**Normalization to BCNF:**

```
COURSE_INSTRUCTOR:
┌──────────┬────────────┐
│ CourseID │ Instructor │
├──────────┼────────────┤
│  CS101   │  Dr. Smith │
│  CS101   │  Dr. Jones │
│  CS201   │  Dr. Smith │
│  EE101   │  Dr. Brown │
└──────────┴────────────┘
PK: (CourseID, Instructor)
FK: Instructor → INSTRUCTOR_ROOM

INSTRUCTOR_ROOM:
┌────────────┬──────────┐
│ Instructor │   Room   │
├────────────┼──────────┤
│  Dr. Smith │   E301   │
│  Dr. Jones │   E302   │
│  Dr. Brown │   E401   │
└────────────┴──────────┘
PK: Instructor

Now in BCNF: Every determinant is a superkey!
```

#### 5. Comparison of Normal Forms

```
┌─────────────┬──────────────────────────────────────────────┐
│ Normal Form │ Requirement                                  │
├─────────────┼──────────────────────────────────────────────┤
│ 1NF         │ Atomic attributes                            │
├─────────────┼──────────────────────────────────────────────┤
│ 2NF         │ 1NF + No partial dependency                  │
│             │ (for non-prime attributes)                   │
├─────────────┼──────────────────────────────────────────────┤
│ 3NF         │ 2NF + No transitive dependency               │
│             │ (for non-prime attributes)                   │
│             │ OR dependent is prime attribute              │
├─────────────┼──────────────────────────────────────────────┤
│ BCNF        │ For every FD X → A,                          │
│             │ X must be a superkey                         │
│             │ (Stricter than 3NF)                          │
└─────────────┴──────────────────────────────────────────────┘

Hierarchy:
BCNF ⊂ 3NF ⊂ 2NF ⊂ 1NF

(Every BCNF relation is in 3NF, every 3NF is in 2NF, etc.)
```

**Summary Table:**

```
┌──────────┬──────────────┬────────────────┬──────────────┐
│ Relation │ Allows Part. │ Allows Trans.  │ Non-SK Det.  │
│          │ Dependency?  │ Dependency?    │ Allowed?     │
├──────────┼──────────────┼────────────────┼──────────────┤
│ 1NF      │ Yes          │ Yes            │ Yes          │
│ 2NF      │ No           │ Yes            │ Yes          │
│ 3NF      │ No           │ No (for NP)    │ Sometimes*   │
│ BCNF     │ No           │ No             │ No           │
└──────────┴──────────────┴────────────────┴──────────────┘

* 3NF allows non-superkey determinant if dependent is prime attribute
  NP = Non-Prime attributes
```

### C. Decomposition

#### 1. Purpose of Decomposition

**Goal:** Split relations to achieve higher normal forms while preserving:
1. **Lossless Join:** Can reconstruct original data
2. **Dependency Preservation:** All FDs can be checked without joins

#### 2. Lossless Join Decomposition

**Definition:** Decomposition R → {R1, R2} is lossless if:
```
R = R1 ⨝ R2 (natural join)
```

**Lossless Join Test:**

For decomposition R(A, B, C) → {R1(A, B), R2(B, C)}:

**Lossless if:** (R1 ∩ R2) → R1 OR (R1 ∩ R2) → R2

In other words, common attributes must be a key in at least one relation.

**Example:**

```
R(StudentID, Name, Major, DeptBuilding)
FDs: StudentID → Name, Major
     Major → DeptBuilding

Decomposition:
R1(StudentID, Name, Major)
R2(Major, DeptBuilding)

R1 ∩ R2 = {Major}
Check: Major → DeptBuilding ✓ (Major is key in R2)
Result: Lossless ✓
```

**Lossy Decomposition Example:**

```
R(A, B, C)
FDs: A → B

Bad Decomposition:
R1(A, B)
R2(B, C)

R1 ∩ R2 = {B}
Check: B → A? No
Check: B → C? No
Result: Lossy! ✗

Original data:
┌───┬───┬───┐
│ A │ B │ C │
├───┼───┼───┤
│ a1│ b1│ c1│
│ a1│ b1│ c2│
└───┴───┴───┘

After decomposition and join:
R1: {(a1, b1)}
R2: {(b1, c1), (b1, c2)}

R1 ⨝ R2:
┌───┬───┬───┐
│ A │ B │ C │
├───┼───┼───┤
│ a1│ b1│ c1│ ← Original
│ a1│ b1│ c2│ ← Original
└───┴───┴───┘

Looks okay, but consider:
Original: {(a1, b1, c1), (a1, b1, c2)}
After join: Same (lucky!)

But if data were:
Original: {(a1, b1, c1), (a2, b1, c2)}
R1: {(a1, b1), (a2, b1)}
R2: {(b1, c1), (b1, c2)}

Join produces:
{(a1, b1, c1), (a1, b1, c2), (a2, b1, c1), (a2, b1, c2)}
Extra tuples! Lossy! ✗
```

#### 3. Dependency Preservation

**Definition:** All FDs can be enforced without joining relations.

**Test:** For each FD X → Y in original relation:
- There exists a relation Ri in decomposition where X ∪ Y ⊆ Ri

**Example:**

```
R(StudentID, Major, DeptBuilding)
FDs: 
  F1: StudentID → Major
  F2: Major → DeptBuilding

Decomposition:
R1(StudentID, Major)
R2(Major, DeptBuilding)

Check F1 (StudentID → Major):
  {StudentID, Major} ⊆ R1 ✓ Can be checked in R1

Check F2 (Major → DeptBuilding):
  {Major, DeptBuilding} ⊆ R2 ✓ Can be checked in R2

Result: Dependency Preserving ✓
```

**Non-Preserving Example:**

```
R(A, B, C)
FDs: 
  A → B
  B → C
  A → C (transitive)

BCNF Decomposition:
R1(A, B)
R2(B, C)

Check A → B: {A, B} ⊆ R1 ✓
Check B → C: {B, C} ⊆ R2 ✓
Check A → C: {A, C} ⊆ ? ✗ (Need to join R1 and R2)

Result: Not Dependency Preserving for A → C
(But A → C is implied by A → B and B → C, so acceptable)
```

#### 4. Decomposition Algorithms

**A. 3NF Decomposition (Synthesis)**

**Goal:** Achieve 3NF with lossless join and dependency preservation.

**Algorithm:**
```
Input: Relation R, FDs F
Output: 3NF decomposition

1. Find minimal cover Fc of F
2. For each FD X → Y in Fc:
   Create relation Ri(X ∪ Y)
3. If no relation contains a candidate key of R:
   Add relation Rk containing a candidate key
4. Eliminate redundant relations
```

**Example:**

```
R(A, B, C, D)
FDs: A → BC, C → D

Step 1: Minimal cover (already minimal)
  Fc = {A → B, A → C, C → D}

Step 2: Create relations from FDs
  R1(A, B) from A → B
  R2(A, C) from A → C
  R3(C, D) from C → D

Step 3: Check for candidate key
  Candidate key of R: A
  A ⊆ R1 ∪ R2 ✓ (covered)

Step 4: Eliminate redundant
  No redundant relations

Result: {R1(A, B), R2(A, C), R3(C, D)}
```

**B. BCNF Decomposition**

**Goal:** Achieve BCNF with lossless join (may not preserve dependencies).

**Algorithm:**
```
Input: Relation R, FDs F
Output: BCNF decomposition

1. While R is not in BCNF:
   a. Find FD X → Y that violates BCNF (X not a superkey)
   b. Decompose R into:
      R1 = X ∪ Y
      R2 = R − (Y − X)
   c. Recurse on R1 and R2

2. Return all relations
```

**Example:**

```
R(CourseID, Instructor, Room)
FDs: 
  {CourseID, Instructor} → Room
  Instructor → Room

Candidate Key: {CourseID, Instructor}

Check BCNF:
  Instructor → Room violates BCNF (Instructor not a superkey)

Decompose:
  R1 = Instructor ∪ Room = {Instructor, Room}
  R2 = R − (Room − Instructor) = {CourseID, Instructor}

Result:
  R1(Instructor, Room)
  R2(CourseID, Instructor)

Both are now in BCNF ✓
```

### D. Denormalization

#### When to Denormalize

While normalization reduces redundancy, sometimes denormalization improves performance.

**Scenarios for Denormalization:**

1. **Read-Heavy Applications:**
   - Frequent joins are expensive
   - Denormalize to avoid joins

2. **Reporting/Analytics:**
   - Aggregate data frequently
   - Create denormalized tables for reports

3. **Performance Critical Queries:**
   - Real-time dashboards
   - Denormalize frequently accessed data

**Techniques:**

1. **Add Redundant Columns:**
```sql
-- Instead of joining STUDENT and DEPARTMENT for each query:
STUDENT(StudentID, Name, Major, DeptBuilding)
-- DeptBuilding is redundant but avoids join
```

2. **Materialized Views:**
```sql
CREATE MATERIALIZED VIEW STUDENT_SUMMARY AS
SELECT 
    Major,
    COUNT(*) AS StudentCount,
    AVG(GPA) AS AvgGPA
FROM STUDENT
GROUP BY Major;
-- Precomputed aggregates
```

3. **Partitioning:**
```sql
-- Split large table by year for faster queries
STUDENT_2024, STUDENT_2023, STUDENT_2022, ...
```

**Trade-offs:**

```
✅ Denormalization Benefits:
- Faster reads (no joins)
- Simpler queries
- Better performance for specific use cases

❌ Denormalization Drawbacks:
- Data redundancy
- Update anomalies
- More storage space
- Harder to maintain consistency
```

## 5. Definitions & Key Terminology

| Term | Definition |
| :--- | :--- |
| **Functional Dependency (FD)** | X → Y: X uniquely determines Y |
| **Trivial FD** | Y ⊆ X (always true) |
| **Partial Dependency** | Non-prime attribute depends on part of candidate key |
| **Transitive Dependency** | X → Y, Y → Z implies X → Z |
| **Attribute Closure (X⁺)** | Set of all attributes determined by X |
| **Candidate Key** | Minimal superkey |
| **Prime Attribute** | Part of any candidate key |
| **Non-Prime Attribute** | Not part of any candidate key |
| **1NF** | Atomic attributes, no repeating groups |
| **2NF** | 1NF + No partial dependency |
| **3NF** | 2NF + No transitive dependency (with exceptions) |
| **BCNF** | Every determinant is a superkey |
| **Lossless Join** | Can reconstruct original from decomposition |
| **Dependency Preservation** | All FDs can be checked without joins |
| **Minimal Cover** | Minimal set of FDs equivalent to original |

## 6. Visual Learning 🎨

### 📊 Normal Form Hierarchy

```
        ┌─────────────────────┐
        │    All Relations    │
        └──────────┬──────────┘
                   │
        ┌──────────▼──────────┐
        │        1NF          │ Atomic attributes
        │  (First Normal)     │
        └──────────┬──────────┘
                   │
        ┌──────────▼──────────┐
        │        2NF          │ No partial dependency
        │  (Second Normal)    │
        └──────────┬──────────┘
                   │
        ┌──────────▼──────────┐
        │        3NF          │ No transitive dependency
        │   (Third Normal)    │ (with exceptions)
        └──────────┬──────────┘
                   │
        ┌──────────▼──────────┐
        │        BCNF         │ Every determinant is
        │ (Boyce-Codd Normal) │ a superkey
        └─────────────────────┘
```

### 📊 Table 1: Normal Form Quick Reference

| Normal Form | Key Requirement | Example Violation |
| :--- | :--- | :--- |
| **1NF** | Atomic values | PhoneNumbers: "123, 456" |
| **2NF** | No partial dependency | {StudentID, CourseID} → StudentName |
| **3NF** | No transitive dependency | StudentID → Major → Building |
| **BCNF** | Determinant is superkey | Instructor → Room (not a key) |

### 📊 Table 2: Anomalies Prevented

| Anomaly | Description | Prevented By |
| :--- | :--- | :--- |
| **Update** | Same data in multiple places | 2NF, 3NF, BCNF |
| **Insert** | Cannot add data without other data | 2NF, 3NF, BCNF |
| **Delete** | Deleting removes other information | 2NF, 3NF, BCNF |

## 7. Solved Examples

### Example 1: Finding Attribute Closure

**Problem:** R(A, B, C, D, E), FDs: A → BC, CD → E, B → D. Find A⁺.

**Solution:**

```
Step 1: A⁺ = {A}

Step 2: Apply FDs
Iteration 1:
- A → BC: A ⊆ {A} ✓ → A⁺ = {A, B, C}
- CD → E: CD ⊄ {A, B, C} ✗
- B → D: B ⊆ {A, B, C} ✓ → A⁺ = {A, B, C, D}

Iteration 2:
- CD → E: CD ⊆ {A, B, C, D} ✓ → A⁺ = {A, B, C, D, E}

No more changes.

Result: A⁺ = {A, B, C, D, E}

Since A⁺ contains all attributes, A is a superkey.
```

---

### Example 2: Finding Candidate Keys

**Problem:** R(A, B, C, D), FDs: AB → C, C → D. Find all candidate keys.

**Solution:**

```
Step 1: Categorize attributes
- Left-only: A, B (must be in all keys)
- Right-only: D (cannot be in any key)
- Both sides: C (may or may not be in keys)

Step 2: Check combinations starting with {A, B}

{A, B}⁺:
- {A, B}⁺ = {A, B}
- AB → C: {A, B}⁺ = {A, B, C}
- C → D: {A, B}⁺ = {A, B, C, D} = all attributes ✓

{A, B} is a superkey and minimal.

Step 3: Check if any subset is a key
- A⁺ = {A} (not all attributes)
- B⁺ = {B} (not all attributes)

Result: Candidate Key = {A, B} (only one)
```

---

### Example 3: Checking Normal Forms

**Problem:** R(StudentID, CourseID, Instructor, Grade), FDs: {StudentID, CourseID} → Instructor, Grade; Instructor → Department. What normal form is R in?

**Solution:**

```
Candidate Key: {StudentID, CourseID}
Prime Attributes: StudentID, CourseID
Non-Prime: Instructor, Grade, Department

1NF: ✓ All attributes atomic

2NF Check: Any partial dependencies?
- StudentID → ? No
- CourseID → ? No
- No partial dependencies ✓

3NF Check: Any transitive dependencies?
- {StudentID, CourseID} → Instructor → Department
- Department depends transitively on key ✗

BCNF Check:
- Instructor → Department
- Instructor is not a superkey ✗

Result: R is in 2NF but not 3NF (or BCNF)
```

---

### Example 4: Normalizing to 3NF

**Problem:** R(StudentID, CourseID, Instructor, Grade, Department) with FDs from Example 3. Normalize to 3NF.

**Solution:**

```
FDs:
F1: {StudentID, CourseID} → Instructor
F2: {StudentID, CourseID} → Grade
F3: Instructor → Department

Violating FD (transitive): F3

Decomposition:
R1(StudentID, CourseID, Instructor, Grade)
  FDs: F1, F2
  PK: {StudentID, CourseID}

R2(Instructor, Department)
  FDs: F3
  PK: Instructor

Check R1: No transitive dependency ✓ (3NF)
Check R2: No transitive dependency ✓ (3NF)

Lossless: R1 ∩ R2 = {Instructor}, Instructor → Department ✓
Dependency Preserving: All FDs can be checked ✓

Result: {R1, R2} in 3NF
```

---

### Example 5: BCNF Decomposition

**Problem:** R(A, B, C) with FDs: AB → C, C → B. Decompose to BCNF.

**Solution:**

```
Candidate Keys: 
- A⁺ = {A} ✗
- B⁺ = {B} ✗
- C⁺ = {B, C} ✗
- AB⁺ = {A, B, C} ✓
- AC⁺ = {A, B, C} ✓

Candidate Keys: {AB}, {AC}

BCNF Check:
- AB → C: AB is a superkey ✓
- C → B: C is NOT a superkey ✗

Violating FD: C → B

Decomposition:
R1 = C ∪ B = {C, B}
R2 = R − (B − C) = {A, C}

R1(C, B): 
  FD: C → B
  CK: {C}
  Check: C → B, C is superkey ✓ BCNF

R2(A, C):
  FD: None within R2
  CK: {A, C}
  Check: No non-trivial FDs ✓ BCNF

Result: {R1(C, B), R2(A, C)} in BCNF

Lossless: R1 ∩ R2 = {C}, C → B ✓
Dependency Preserving: AB → C requires join to check ✗
```

---

### Example 6: Minimal Cover

**Problem:** Find minimal cover for F = {A → BC, B → C, A → B, AB → C}.

**Solution:**

```
Step 1: Decompose RHS to single attributes
F = {A → B, A → C, B → C, A → B, AB → C}

Step 2: Remove redundant FDs
- A → B appears twice; remove duplicate
F = {A → B, A → C, B → C, AB → C}

- Check AB → C: 
  {A, B}⁺ using {A → B, A → C, B → C}
  = {A, B, C}
  C is already in closure, so AB → C is redundant
F = {A → B, A → C, B → C}

- Check A → C:
  A⁺ using {A → B, B → C} = {A, B, C}
  C is in closure via A → B → C, so A → C is redundant
F = {A → B, B → C}

Step 3: Check for extraneous attributes (none here)

Result: Minimal Cover = {A → B, B → C}
```

---

### Example 7: Lossless Join Test

**Problem:** R(A, B, C), F = {A → B, B → C}. Is decomposition R1(A, B), R2(B, C) lossless?

**Solution:**

```
R1 ∩ R2 = {B}

Lossless if: B → R1 OR B → R2

Check B → AB:
  B⁺ = {B, C} (using F)
  AB ⊄ {B, C} ✗

Check B → BC:
  B⁺ = {B, C}
  BC ⊆ {B, C} ✓

Result: Lossless ✓ (B is a key in R2)
```

---

### Example 8: Dependency Preservation

**Problem:** R(A, B, C, D), F = {A → B, B → C, C → D}. Decomposition: R1(A, B), R2(B, C), R3(C, D). Is it dependency preserving?

**Solution:**

```
Check each FD:

F1: A → B
  {A, B} ⊆ R1 ✓ Can be checked in R1

F2: B → C
  {B, C} ⊆ R2 ✓ Can be checked in R2

F3: C → D
  {C, D} ⊆ R3 ✓ Can be checked in R3

Result: Dependency Preserving ✓
All FDs can be enforced without joins.
```

## 8. Practice Questions

### Basic Level

1. Define functional dependency with an example.
2. What is the difference between a superkey and a candidate key?
3. Explain Armstrong's Axioms (reflexivity, augmentation, transitivity).
4. What is 1NF? Give an example of a relation not in 1NF.
5. Define partial dependency and give an example.
6. What is transitive dependency?
7. State the requirements for 2NF.
8. State the requirements for 3NF.
9. What is BCNF? How does it differ from 3NF?
10. What is attribute closure? How is it computed?

### Intermediate Level

11. R(A, B, C), F = {A → B, B → C}. Find A⁺.
12. R(A, B, C, D), F = {AB → C, C → D}. Find all candidate keys.
13. Determine the highest normal form: R(StudentID, Name, Major, Building) with StudentID → Name, Major; Major → Building.
14. Normalize to 3NF: R(EmpID, ProjectID, EmpName, ProjectName) with EmpID → EmpName, ProjectID → ProjectName.
15. Given FDs {A → BC, B → C, AB → D}, find minimal cover.
16. R(A, B, C), decompose to {R1(A, B), R2(B, C)}. Is it lossless if FD: B → C?
17. Find all candidate keys for R(A, B, C, D) with FDs: A → B, BC → D, D → A.
18. Is R(CourseID, Instructor, Room) with {CourseID, Instructor} → Room, Instructor → Room in BCNF?
19. Decompose R(A, B, C) with FDs A → B, B → C to BCNF.
20. Check if decomposition {R1(A, B, C), R2(C, D, E)} of R(A, B, C, D, E) with A → BC, C → DE preserves dependencies.

### Advanced Level

21. Prove using Armstrong's Axioms: If X → Y and Y → Z, then X → Z.
22. Design a 3NF decomposition algorithm and apply it to R(A, B, C, D) with FDs: A → B, B → CD.
23. Compare lossless join vs dependency preservation. Can we always achieve both?
24. Given R(A, B, C, D, E) with FDs: A → B, BC → D, D → E. Decompose to BCNF and check properties.
25. When would you deliberately denormalize a database? Discuss trade-offs with examples.

## 9. Common Misconceptions

### ❌ Misconception 1: "BCNF is always better than 3NF"
**✅ Reality:** BCNF may not preserve all functional dependencies. 3NF is often a better practical choice (preserves dependencies, still eliminates most anomalies).

### ❌ Misconception 2: "More normalization is always better"
**✅ Reality:** Over-normalization can hurt query performance. Balance normalization with practical requirements. Denormalization is sometimes necessary.

### ❌ Misconception 3: "Candidate keys and primary keys are the same"
**✅ Reality:** Candidate keys are all minimal superkeys. Primary key is the chosen candidate key (only one).

### ❌ Misconception 4: "If X → Y, then Y → X"
**✅ Reality:** Functional dependencies are NOT symmetric. X → Y does NOT imply Y → X.

### ❌ Misconception 5: "2NF only applies to composite keys"
**✅ Reality:** Correct! Partial dependency can only occur with composite candidate keys. Relations with single-attribute keys automatically satisfy 2NF (if in 1NF).

### ❌ Misconception 6: "Lossless join means no data loss"
**✅ Reality:** "Lossless" means no spurious tuples generated after join. It's about not creating extra (incorrect) data, not about preserving existing data.

### ❌ Misconception 7: "All relations in 3NF are in BCNF"
**✅ Reality:** False. A relation can be in 3NF but not BCNF (e.g., when determinant is not a superkey but dependent is a prime attribute).

## 10. Quick Revision Notes

### Normal Form Requirements

**1NF:**
- ✓ Atomic values
- ✗ No multi-valued attributes
- ✗ No repeating groups

**2NF:**
- ✓ Must be in 1NF
- ✗ No partial dependency (for non-prime attributes)

**3NF:**
- ✓ Must be in 2NF
- ✗ No transitive dependency
- ✓ OR dependent is prime attribute

**BCNF:**
- ✓ For every FD X → A, X must be a superkey
- ✗ No exceptions

### Key Algorithms

**Attribute Closure (X⁺):**
```
1. X⁺ = X
2. Repeat: For each FD Y → Z, if Y ⊆ X⁺, add Z to X⁺
3. Stop when no change
```

**Finding Candidate Keys:**
```
1. Identify left-only attributes (must be in key)
2. Compute closure of combinations
3. Minimal set with full closure = candidate key
```

**Lossless Join Test:**
```
Decomposition R → {R1, R2} is lossless if:
(R1 ∩ R2) → R1 OR (R1 ∩ R2) → R2
```

### Quick Decision Tree

```
Is relation in 1NF? (atomic values)
  ↓ YES
Is relation in 2NF? (no partial dependency)
  ↓ YES
Is relation in 3NF? (no transitive dependency for non-prime)
  ↓ YES
Is relation in BCNF? (all determinants are superkeys)
  ↓ YES
Optimal normalization achieved!
```

## 11. Further Reading

1. **Advanced Normal Forms:**
   - 4NF (Fourth Normal Form - Multi-Valued Dependencies)
   - 5NF (Fifth Normal Form - Join Dependencies)
   - Domain-Key Normal Form (DKNF)

2. **Decomposition Algorithms:**
   - Chase Test for lossless join
   - Synthesis Algorithm for 3NF
   - Decomposition Algorithm for BCNF

3. **Practical Database Design:**
   - Dimensional Modeling (Star Schema, Snowflake)
   - Data Warehousing
   - NoSQL Design Patterns

4. **Tools and Techniques:**
   - ER-to-Relational Mapping
   - Reverse Engineering from Databases
   - Automated Normalization Tools

---

**End of Chapter 14**
