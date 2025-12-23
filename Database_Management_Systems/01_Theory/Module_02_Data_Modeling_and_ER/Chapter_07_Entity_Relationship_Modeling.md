# Chapter 07: Entity-Relationship (ER) Modeling

## 1. Chapter Objective
To master the Entity-Relationship (ER) model for conceptual database design, including entities, attributes, relationships, cardinality constraints, participation, and weak entities—the foundation for designing real-world database schemas.

## 2. Syllabus Coverage
* **Topic:** Entity-Relationship (ER) Modeling
* **Module:** 02 (Data Modeling and ER)
* **Key Areas:** ER diagrams, entity types, relationship types, attributes, constraints, weak entities

## 3. Conceptual Introduction
The Entity-Relationship (ER) model is a high-level conceptual data model that provides a graphical representation of the logical structure of a database. It helps database designers communicate with stakeholders and serves as a blueprint before physical implementation.

* **The Big Picture:** ER modeling bridges the gap between user requirements and database implementation. It captures "what" data to store and how entities relate, without worrying about "how" data is physically stored—like an architect's blueprint shows room layouts and connections without detailing electrical wiring.

* **Real-World Analogy:** Think of a university system: Students enroll in Courses, Departments offer Courses, Professors teach Courses. The ER model captures these entities (Student, Course, Department, Professor) and their relationships (enrolls, offers, teaches) with constraints (a Course must belong to one Department, a Student can enroll in multiple Courses).

## 4. Core Theory Explanation

### A. Basic ER Components

#### 1. Entity and Entity Set

**Entity:**
- A "thing" or "object" in the real world that is distinguishable from other objects
- Has an independent existence
- Examples: A particular student (John), a specific course (CS101), a department (Computer Science)

**Entity Set:**
- A collection of similar entities of the same type
- Examples: All students, all courses, all departments

**Entity Types:**

**1. Strong Entity:**
- Has its own primary key
- Exists independently
- Represented by single rectangle

```
┌─────────────────┐
│    STUDENT      │  ← Strong Entity
├─────────────────┤
│ StudentID (PK)  │
│ Name            │
│ Email           │
│ DOB             │
└─────────────────┘
```

**2. Weak Entity:**
- Doesn't have its own primary key
- Depends on another (strong) entity for identification
- Represented by double rectangle
- Has partial key (discriminator)

```
┌═════════════════┐
║   DEPENDENT     ║  ← Weak Entity (double rectangle)
╞═════════════════╡
║ DependentName   ║  ← Partial Key
║ Relationship    ║
║ Age             ║
└─────────────────┘
        ↑
        │ Identifying Relationship
        │
┌─────────────────┐
│    EMPLOYEE     │  ← Strong Entity (owner)
├─────────────────┤
│ EmployeeID (PK) │
│ Name            │
└─────────────────┘

Full key of DEPENDENT = EmployeeID + DependentName
```

**Example:**
- **Strong Entity:** EMPLOYEE (has EmployeeID as primary key)
- **Weak Entity:** DEPENDENT (depends on EMPLOYEE, partial key is DependentName)
- A dependent cannot exist without an employee

#### 2. Attributes

**Definition:** Properties or characteristics of an entity or relationship.

**Types of Attributes:**

**A. Simple (Atomic) Attribute:**
- Cannot be divided further
- Examples: Age, Gender, SSN

```
    (Age)
      │
┌─────▼──────┐
│  STUDENT   │
└────────────┘
```

**B. Composite Attribute:**
- Can be divided into smaller sub-parts
- Examples: Name (FirstName, MiddleName, LastName), Address (Street, City, State, Zip)

```
        Name
       / | \
      /  |  \
  First Middle Last
    │     │     │
┌───▼─────▼─────▼──┐
│     PERSON       │
└──────────────────┘

Address → {Street, City, State, Zip}
```

**C. Single-Valued Attribute:**
- Has only one value for an entity
- Examples: DateOfBirth, StudentID

**D. Multi-Valued Attribute:**
- Can have multiple values for an entity
- Represented by double oval
- Examples: PhoneNumbers, EmailAddresses, Skills

```
  ((PhoneNumbers))  ← Double oval
        │
  ┌─────▼──────┐
  │  EMPLOYEE  │
  └────────────┘

Employee can have multiple phone numbers: {9876543210, 8765432109}
```

**E. Derived Attribute:**
- Value can be derived from other attributes
- Represented by dashed oval
- Not stored in database
- Examples: Age (from DateOfBirth), TotalSalary (from BaseSalary + Bonus)

```
    (DateOfBirth)    (...Age...)  ← Dashed oval (derived)
          │              ↑
    ┌─────▼──────────────┤
    │      PERSON        │
    └────────────────────┘

Age = CurrentYear - BirthYear (derived, not stored)
```

**F. Stored Attribute:**
- Value is stored in the database
- Examples: DateOfBirth, BaseSalary

**Attribute Classification Table:**

```
┌────────────────┬──────────────────┬──────────────────────────┐
│ Attribute Type │ Symbol           │ Example                  │
├────────────────┼──────────────────┼──────────────────────────┤
│ Simple         │ (Name)           │ SSN, Age                 │
│ Composite      │ (Address)─┬─┬─┐ │ Name→First,Middle,Last   │
│ Single-valued  │ (DOB)            │ StudentID, Gender        │
│ Multi-valued   │ ((Phones))       │ PhoneNumbers, Skills     │
│ Derived        │ (...Age...)      │ Age from DOB             │
│ Stored         │ (DOB)            │ DateOfBirth              │
└────────────────┴──────────────────┴──────────────────────────┘
```

**Complete Entity Example:**

```
  (StudentID)  (Name)     ((Emails))  (...Age...)
       │         │             │           │
       │    ┌────┴────┐        │           │
       │    │         │        │           │
       │  (First) (Last)       │           │
       │                       │           │
  ┌────▼───────────────────────▼───────────▼──┐
  │           STUDENT                          │
  ├────────────────────────────────────────────┤
  │ StudentID: Simple, Single-valued (PK)      │
  │ Name: Composite (First, Last)              │
  │ Emails: Multi-valued                       │
  │ Age: Derived from DOB                      │
  │ DOB: Simple, Single-valued, Stored    (DOB)│
  └────────────────────────────────────────┬───┘
                                           │
                                      (Stored)
```

#### 3. Keys in ER Model

**A. Super Key:**
- Any combination of attributes that uniquely identifies an entity
- Examples: {StudentID}, {SSN}, {StudentID, Name}, {SSN, Email}

**B. Candidate Key:**
- Minimal super key (no redundant attributes)
- Examples: {StudentID}, {SSN}, {Email}

**C. Primary Key:**
- Chosen candidate key for identification
- Underlined in ER diagram
- Example: StudentID

**D. Partial Key:**
- Attribute that partially identifies a weak entity
- Dashed underline in ER diagram
- Example: DependentName (in DEPENDENT entity)

```
Strong Entity:
┌─────────────────┐
│    STUDENT      │
├─────────────────┤
│ StudentID       │ ← Underlined (Primary Key)
│ SSN             │ ← Could also be candidate key
│ Email           │ ← Could also be candidate key
│ Name            │
└─────────────────┘

Weak Entity:
┌═════════════════┐
║   DEPENDENT     ║
╞═════════════════╡
║ DependentName   ║ ← Dashed underline (Partial Key)
║ Age             ║
║ Relationship    ║
└─────────────────┘
```

### B. Relationships and Relationship Sets

#### 1. Relationship

**Definition:** An association among entities.

**Examples:**
- Student **enrolls in** Course
- Professor **teaches** Course
- Department **offers** Course

**Relationship Set:** Collection of similar relationships.

```
STUDENT ─────[Enrolls]───── COURSE
   │                            │
   John ─────────────────────── CS101
   Mary ─────────────────────── CS101
   John ─────────────────────── MATH201
   Bob  ─────────────────────── CS201
```

**Relationship Representation:**

```
┌─────────────┐           ┌─────────────┐
│   STUDENT   │           │   COURSE    │
├─────────────┤           ├─────────────┤
│ StudentID   │◄─────────►│ CourseID    │
│ Name        │  Enrolls  │ CourseName  │
│ Email       │           │ Credits     │
└─────────────┘           └─────────────┘
         ╲                   ╱
          ╲                 ╱
           ╲               ╱
            ◇   Enrolls   ◇  ← Relationship (diamond)
           ╱               ╲
          ╱                 ╲
         ╱                   ╲
```

#### 2. Degree of Relationship

**Degree:** Number of entity sets participating in a relationship.

**A. Unary (Recursive) - Degree 1:**
- Single entity set participates
- Example: Employee supervises Employee

```
┌─────────────┐
│   EMPLOYEE  │
├─────────────┤
│ EmployeeID  │─┐
│ Name        │ │
│ Position    │ │ Supervises
└─────────────┘ │
       ▲        │
       └────────┘

Supervisor ─[supervises]→ Subordinate
  (Both are EMPLOYEE)
```

**B. Binary - Degree 2:**
- Two entity sets participate
- Most common type
- Examples: Student enrolls Course, Professor teaches Course

```
┌─────────────┐         ┌─────────────┐
│   STUDENT   │◄───────►│   COURSE    │
└─────────────┘ Enrolls └─────────────┘
```

**C. Ternary - Degree 3:**
- Three entity sets participate
- Example: Supplier supplies Part to Project

```
        ┌─────────────┐
        │  SUPPLIER   │
        └──────┬──────┘
               │
               │
        ┌──────▼──────┐
        │   Supply    │  ← Ternary Relationship
        └──────┬──────┘
          ┌────┴────┐
          │         │
     ┌────▼───┐ ┌──▼─────┐
     │  PART  │ │PROJECT │
     └────────┘ └────────┘

Meaning: Supplier S supplies Part P to Project J
Example: (Supplier=ABC, Part=Bolt, Project=Bridge)
```

**D. N-ary - Degree N:**
- N entity sets participate
- Example: Student takes Course from Professor in Semester

#### 3. Cardinality Constraints

**Definition:** Number of relationship instances an entity can participate in.

**A. One-to-One (1:1):**
- Each entity in A relates to at most one entity in B, and vice versa
- Example: Employee manages Department (one manager per department)

```
┌─────────────┐   1       1   ┌─────────────┐
│   EMPLOYEE  │◄──────────────►│ DEPARTMENT  │
└─────────────┘    Manages     └─────────────┘

Employee E1 → Department D1
Employee E2 → Department D2
Employee E3 → No department
Department D3 → No manager (temporarily)

Each employee manages at most one department.
Each department is managed by at most one employee.
```

**B. One-to-Many (1:N):**
- Each entity in A can relate to many entities in B
- Each entity in B relates to at most one entity in A
- Example: Department offers many Courses

```
┌─────────────┐   1       N   ┌─────────────┐
│ DEPARTMENT  │◄──────────────►│   COURSE    │
└─────────────┘    Offers      └─────────────┘

CS Department → {CS101, CS201, CS301, CS401}
EE Department → {EE101, EE201}
Course CS101 → CS Department (only one)

One department offers many courses.
Each course is offered by one department.
```

**C. Many-to-One (N:1):**
- Reverse of one-to-many
- Many entities in A relate to one entity in B
- Example: Many Students belong to one Department

```
┌─────────────┐   N       1   ┌─────────────┐
│   STUDENT   │◄──────────────►│ DEPARTMENT  │
└─────────────┘  BelongsTo     └─────────────┘

Students {S1, S2, S3, S4} → CS Department
Students {S5, S6} → EE Department
Student S1 → CS Department (only one)
```

**D. Many-to-Many (M:N):**
- Each entity in A can relate to many entities in B, and vice versa
- Example: Students enroll in many Courses, Courses have many Students

```
┌─────────────┐   M       N   ┌─────────────┐
│   STUDENT   │◄──────────────►│   COURSE    │
└─────────────┘    Enrolls     └─────────────┘

Student S1 → {CS101, MATH201, PHYS101}
Student S2 → {CS101, CS201}
Course CS101 → {S1, S2, S3, S4, S5}
Course MATH201 → {S1, S6, S7}

A student can enroll in many courses.
A course can have many students.
```

**Cardinality Notation Summary:**

```
┌────────────┬──────────────────────────────────────────────┐
│ Notation   │ Meaning                                      │
├────────────┼──────────────────────────────────────────────┤
│ 1:1        │ One-to-One (unique on both sides)            │
│ 1:N        │ One-to-Many (one parent, many children)      │
│ N:1        │ Many-to-One (many children, one parent)      │
│ M:N        │ Many-to-Many (many on both sides)            │
└────────────┴──────────────────────────────────────────────┘

Alternative Notations:
- Min-Max: (0,1), (1,1), (0,N), (1,N)
- Chen Notation: 1, N, M
- Crow's Foot: ─<  (one), ─<  (many)
```

#### 4. Participation Constraints

**Definition:** Whether all entities must participate in a relationship.

**A. Total Participation (Mandatory):**
- Every entity must participate
- Represented by double line
- Example: Every Course must be offered by a Department

```
┌─────────────┐       ┌═════════════┐
│ DEPARTMENT  │◄──────╫   COURSE    ║
└─────────────┘       ╚═════════════╝
      1:N                Double line = Total

Every course MUST be offered by exactly one department.
A department may offer zero or more courses.
```

**B. Partial Participation (Optional):**
- Not all entities need to participate
- Represented by single line
- Example: Not every Student has enrolled in a Course

```
┌─────────────┐       ┌─────────────┐
│   STUDENT   │◄──────┤   COURSE    │
└─────────────┘       └─────────────┘
      M:N           Enrolls

A student may enroll in zero or more courses (optional).
A course may have zero or more students (optional).
```

**Combined Example:**

```
┌─────────────┐   1      N    ┌═════════════┐
│ DEPARTMENT  │◄───────────────╫   EMPLOYEE  ║
└─────────────┘    WorksFor    ╚═════════════╝
 Single line                    Double line

- Department: Partial participation (may have 0 employees)
- Employee: Total participation (must work for 1 department)

Every employee MUST work for exactly one department.
A department may have zero or more employees.
```

**Participation Table:**

```
┌───────────────┬──────────────┬──────────────────────────┐
│ Participation │ Symbol       │ Meaning                  │
├───────────────┼──────────────┼──────────────────────────┤
│ Total         │ Double line  │ Every entity must relate │
│               │ (══)         │ At least one instance    │
├───────────────┼──────────────┼──────────────────────────┤
│ Partial       │ Single line  │ Entity may or may not    │
│               │ (──)         │ Zero or more instances   │
└───────────────┴──────────────┴──────────────────────────┘
```

#### 5. Relationship Attributes

Relationships can have their own attributes.

**Example: Enrolls Relationship**

```
     ((Grade))  (EnrollDate)  ← Relationship Attributes
          │         │
    ┌─────▼─────────▼─────┐
    │      Enrolls        │  ← Relationship
    └─────┬───────────┬───┘
          │           │
┌─────────▼────┐  ┌──▼──────────┐
│   STUDENT    │  │   COURSE    │
├──────────────┤  ├─────────────┤
│ StudentID    │  │ CourseID    │
│ Name         │  │ CourseName  │
└──────────────┘  └─────────────┘

Enrolls(StudentID, CourseID, Grade, EnrollDate)
- Grade and EnrollDate belong to the relationship, not to Student or Course
```

**When to Use Relationship Attributes:**

**For M:N relationships:**
- Attributes belong to the relationship
- Example: Grade (depends on both Student and Course)

```
Student S1 enrolls in Course C1 → Grade = A
Student S1 enrolls in Course C2 → Grade = B
Student S2 enrolls in Course C1 → Grade = A-

Grade is not a property of Student alone or Course alone.
```

**For 1:N or 1:1 relationships:**
- Can be migrated to the N side or either side (1:1)
- Example: StartDate in WorksFor (Employee to Department)

```
Option 1: Relationship attribute
┌──────────┐      (StartDate)      ┌────────────┐
│ EMPLOYEE ◄────────┬──────────────┤ DEPARTMENT │
└──────────┘    WorksFor           └────────────┘

Option 2: Migrate to Employee
┌──────────┐                       ┌────────────┐
│ EMPLOYEE ◄───────────────────────┤ DEPARTMENT │
│ StartDate│      WorksFor         └────────────┘
└──────────┘

Both are equivalent; prefer Option 2 for simplicity.
```

### C. Weak Entity and Identifying Relationship

#### 1. Weak Entity

**Definition:** An entity that cannot exist without another entity (owner/parent).

**Characteristics:**
- No primary key of its own
- Has partial key (discriminator)
- Depends on strong entity via identifying relationship
- Double rectangle notation
- Full key = Owner's primary key + Partial key

**Example: EMPLOYEE and DEPENDENT**

```
┌─────────────┐                    ┌═════════════┐
│   EMPLOYEE  │◄═══════════════════║  DEPENDENT  ║
├─────────────┤                    ╞═════════════╡
│ EmployeeID  │◄──┐                ║ DependentName   ← Partial key
│ Name        │   │  Identifying   ║ Relationship║    (dashed underline)
│ Salary      │   │  Relationship  ║ Age         ║
└─────────────┘   │  (double line  ╚═════════════╝
                  │   & diamond)
                  │
              ┌───┴───┐
              ║  Has  ║  ← Double diamond
              └───────┘

Full key of DEPENDENT = {EmployeeID, DependentName}
- EmployeeID: From EMPLOYEE (owner)
- DependentName: Partial key of DEPENDENT

Example instances:
- (EmployeeID=101, DependentName="Son")
- (EmployeeID=101, DependentName="Daughter")
- (EmployeeID=102, DependentName="Son")

Without EmployeeID, we cannot distinguish "Son" dependents.
```

**Identifying Relationship:**
- Connects weak entity to owner (strong entity)
- Double diamond notation
- Weak entity has total participation (double line)

**Why Weak Entities?**
- Dependent doesn't make sense without an Employee
- Invoice Line Item doesn't make sense without an Invoice
- Room Number doesn't make sense without a Building

**Another Example: BUILDING and ROOM**

```
┌──────────────┐                   ┌═════════════┐
│   BUILDING   │◄══════════════════║    ROOM     ║
├──────────────┤                   ╞═════════════╡
│ BuildingID   │◄──┐               ║ RoomNumber  ║ ← Partial key
│ Name         │   │  Contains     ║ Capacity    ║
│ Address      │   │               ║ Floor       ║
└──────────────┘   │               ╚═════════════╝
                   │
               ┌───┴───┐
               ║Contains║
               └───────┘

Full key of ROOM = {BuildingID, RoomNumber}
- Room 101 in Building A ≠ Room 101 in Building B
```

### D. Complete ER Diagram Example

**University Database:**

```
        ((Phones))  (Name)        (DeptName)
             │         │              │
             │    ┌────┴────┐         │
             │    │         │         │
             │  (First) (Last)        │
             │                        │
        ┌────▼────────────────────────▼────┐
        │         PROFESSOR                │
        ├───────────────────────────────────┤
        │ ProfessorID (PK)                  │
        │ Email                             │
        │ Office                            │
        └────────┬──────────────────┬───────┘
                 │ 1                │
                 │                  │ N
                 │                  │
            ┌────▼────┐        ┌───▼────────┐
            │ Advises │        │   Teaches  │
            └────┬────┘        └───┬────────┘
                 │ N               │ M
                 │                 │
        ┌────────▼─────────┐  ┌────▼─────────┐
        │     STUDENT      │  │    COURSE    │
        ├──────────────────┤  ├──────────────┤
        │ StudentID (PK)   │  │ CourseID(PK) │
        │ Name             │  │ CourseName   │
        │ Email            │  │ Credits      │
        │ DOB              │  │ Level        │
        │ ...Age...        │  └──────┬───────┘
        └──────────┬───────┘         │ N
                   │ M               │
                   │                 │
                   │  ┌──────────┐   │
                   └──┤ Enrolls  ├───┘
                      │ (Grade)  │ ← Relationship attribute
                      │(EnrollDt)│
                      └──────────┘

Relationships:
1. Professor ADVISES Student (1:N)
   - One professor advises many students
   - One student has one advisor

2. Professor TEACHES Course (M:N)
   - A professor teaches multiple courses
   - A course may be taught by multiple professors

3. Student ENROLLS IN Course (M:N)
   - A student enrolls in multiple courses
   - A course has multiple students enrolled
   - Has attributes: Grade, EnrollDate
```

### E. ER to Relational Mapping (Preview)

**Mapping Rules Summary:**

**1. Strong Entity → Table**
```
Entity: STUDENT(StudentID, Name, Email)
Table:  STUDENT(StudentID PK, Name, Email)
```

**2. M:N Relationship → Separate Table**
```
Enrolls(Student, Course) M:N
Table: ENROLLS(StudentID FK, CourseID FK, Grade, EnrollDate)
Primary Key: (StudentID, CourseID)
```

**3. 1:N Relationship → Foreign Key in N side**
```
Department OFFERS Course (1:N)
Add DepartmentID as FK in COURSE table
```

**4. Weak Entity → Table with Composite Key**
```
DEPENDENT(EmployeeID FK, DependentName, Age)
Primary Key: (EmployeeID, DependentName)
```

## 5. Definitions & Key Terminology

| Term | Definition |
| :--- | :--- |
| **Entity** | A distinguishable object/thing in the real world |
| **Entity Set** | Collection of similar entities |
| **Strong Entity** | Entity with its own primary key |
| **Weak Entity** | Entity dependent on another entity for identification |
| **Attribute** | Property or characteristic of an entity |
| **Simple Attribute** | Atomic, cannot be divided (e.g., Age) |
| **Composite Attribute** | Can be divided into sub-parts (e.g., Name → First, Last) |
| **Single-Valued** | Has one value per entity (e.g., DOB) |
| **Multi-Valued** | Can have multiple values per entity (e.g., PhoneNumbers) |
| **Derived Attribute** | Computed from other attributes (e.g., Age from DOB) |
| **Stored Attribute** | Value explicitly stored in database |
| **Relationship** | Association between entities |
| **Degree** | Number of entity sets in a relationship |
| **Cardinality** | Number of instances an entity can participate in |
| **1:1** | One-to-One relationship |
| **1:N** | One-to-Many relationship |
| **M:N** | Many-to-Many relationship |
| **Total Participation** | Every entity must participate (double line) |
| **Partial Participation** | Entity may or may not participate (single line) |
| **Primary Key** | Unique identifier of an entity |
| **Partial Key** | Attribute that partially identifies a weak entity |
| **Identifying Relationship** | Relationship connecting weak entity to owner |

## 6. Visual Learning 🎨

### 📊 ER Notation Summary

```
Entity Types:
┌─────────────┐     Strong Entity (Rectangle)
│   ENTITY    │
└─────────────┘

┌═════════════┐     Weak Entity (Double Rectangle)
║ WEAK_ENTITY ║
╚═════════════╝

Attributes:
(Attribute)         Simple Attribute (Oval)

(  Name   )         Composite Attribute
   /  \            (Oval with branches)
(First)(Last)

((MultiVal))        Multi-Valued Attribute (Double Oval)

(...Derived...)     Derived Attribute (Dashed Oval)

Relationships:
    ◇               Relationship (Diamond)
   / \
  /   \

   ◇◇               Identifying Relationship (Double Diamond)
  /  \

Keys:
Attribute           Primary Key (Underline)

Partial_Key         Partial Key (Dashed Underline)

Cardinality:
───── 1             One
───── N             Many
───── M             Many

Participation:
─────              Partial (Single Line)
═════              Total (Double Line)
```

### 📊 Table 1: Attribute Types Comparison

| Attribute Type | Storage | Example | Use Case |
| :--- | :--- | :--- | :--- |
| **Simple** | Stored | SSN, Age | Cannot be decomposed |
| **Composite** | Store sub-parts | Name → First, Last | Need access to parts |
| **Single-Valued** | One value | StudentID | Unique/single value |
| **Multi-Valued** | Multiple values | PhoneNumbers | Multiple instances |
| **Derived** | Not stored | Age from DOB | Computed values |
| **Stored** | Stored directly | DateOfBirth | Base data |

### 📊 Table 2: Cardinality Constraints

| Type | Notation | Description | Example |
| :--- | :---: | :--- | :--- |
| **One-to-One** | 1:1 | Each entity relates to at most one | Employee manages Department |
| **One-to-Many** | 1:N | One relates to many | Department offers Courses |
| **Many-to-One** | N:1 | Many relate to one | Students belong to Department |
| **Many-to-Many** | M:N | Many relate to many | Students enroll in Courses |

### 📊 Table 3: Participation Constraints

| Participation | Symbol | Meaning | Example |
| :--- | :---: | :--- | :--- |
| **Total** | ══ | Every entity must participate | Every Course offered by Dept |
| **Partial** | ── | Entity may or may not | Student may enroll in Courses |

## 7. Solved Examples

### Example 1: Identifying Entity Types and Attributes

**Problem:** Design an ER model for a Library System with the following requirements:
- Library has books with ISBN, title, author, publisher, year
- Members have member ID, name, address, phone
- Members can borrow books (with issue date and return date)
- A book can have multiple copies
- Track which member borrowed which copy

**Solution:**

**Step 1: Identify Entities**
- BOOK (strong entity)
- BOOK_COPY (weak entity - depends on BOOK)
- MEMBER (strong entity)

**Step 2: Identify Attributes**

```
BOOK:
- ISBN (PK, simple, single-valued)
- Title (simple, single-valued)
- Author (simple, can be multi-valued if multiple authors)
- Publisher (simple, single-valued)
- Year (simple, single-valued)

BOOK_COPY:
- CopyNumber (partial key, simple, single-valued)
- Status (simple, single-valued: Available/Borrowed)

MEMBER:
- MemberID (PK, simple, single-valued)
- Name (composite: FirstName, LastName)
- Address (composite: Street, City, State, Zip)
- Phone (multi-valued: can have multiple phone numbers)
```

**Step 3: Identify Relationships**

```
1. BOOK HAS BOOK_COPY (1:N, identifying relationship)
   - One book has many copies
   - Weak entity relationship

2. MEMBER BORROWS BOOK_COPY (M:N)
   - A member can borrow multiple copies
   - A copy can be borrowed by multiple members (over time)
   - Relationship attributes: IssueDate, ReturnDate
```

**ER Diagram:**

```
    (ISBN) (Title) (Author) (Publisher) (Year)
       │      │       │         │         │
  ┌────▼──────▼───────▼─────────▼─────────▼──┐
  │               BOOK                        │
  └────────────────┬──────────────────────────┘
                   │ 1
                   │
               ┌───▼───┐
               ║  Has  ║  ← Identifying Relationship
               └───┬───┘
                   │ N
  ┌════════════════▼════════════════┐
  ║         BOOK_COPY               ║  ← Weak Entity
  ╞═════════════════════════════════╡
  ║ CopyNumber (Partial Key)        ║
  ║ Status                          ║
  ╚═══════════════┬═════════════════╝
                  │ M
                  │
            ┌─────▼─────┐
            │  Borrows  │  ← M:N Relationship
            │ (IssueDate│     with attributes
            │ ReturnDt) │
            └─────┬─────┘
                  │ N
     ┌────────────▼───────────┐
     │        MEMBER          │
     ├────────────────────────┤
     │ MemberID (PK)          │
     │ Name (First, Last)     │
     │ Address (...)          │
     │ ((Phone))              │
     └────────────────────────┘
```

**Mapping to Tables:**

```sql
BOOK(ISBN PK, Title, Author, Publisher, Year)

BOOK_COPY(ISBN FK, CopyNumber, Status)
  Primary Key: (ISBN, CopyNumber)

MEMBER(MemberID PK, FirstName, LastName, Street, City, State, Zip)

MEMBER_PHONE(MemberID FK, PhoneNumber)
  Primary Key: (MemberID, PhoneNumber)

BORROWS(MemberID FK, ISBN FK, CopyNumber FK, IssueDate, ReturnDate)
  Primary Key: (MemberID, ISBN, CopyNumber, IssueDate)
  Foreign Key: (ISBN, CopyNumber) REFERENCES BOOK_COPY
```

---

### Example 2: Determining Cardinality

**Problem:** Determine the cardinality for the following scenarios:

a) A student can enroll in multiple courses; a course can have multiple students.
b) A department has one dean; a dean manages one department.
c) An employee works in one department; a department has many employees.
d) A project can have multiple employees; an employee can work on multiple projects.

**Solution:**

**a) Student-Course (Enrolls):**
- **Cardinality:** M:N (Many-to-Many)
- **Explanation:** Student S1 → {C1, C2, C3}; Course C1 → {S1, S2, S3}
- **Diagram:**
```
┌─────────┐   M       N   ┌─────────┐
│ STUDENT │◄──────────────►│ COURSE  │
└─────────┘    Enrolls     └─────────┘
```

**b) Department-Dean (ManagedBy):**
- **Cardinality:** 1:1 (One-to-One)
- **Explanation:** Each department has exactly one dean; each dean manages exactly one department
- **Diagram:**
```
┌────────────┐   1       1   ┌──────┐
│ DEPARTMENT │◄──────────────►│ DEAN │
└────────────┘   ManagedBy    └──────┘
```

**c) Employee-Department (WorksIn):**
- **Cardinality:** N:1 (Many-to-One) from Employee to Department
- **Explanation:** Many employees work in one department; an employee works in one department
- **Diagram:**
```
┌──────────┐   N       1   ┌────────────┐
│ EMPLOYEE │◄──────────────►│ DEPARTMENT │
└──────────┘    WorksIn     └────────────┘
```

**d) Employee-Project (WorksOn):**
- **Cardinality:** M:N (Many-to-Many)
- **Explanation:** Employee E1 → {P1, P2}; Project P1 → {E1, E2, E3}
- **Diagram:**
```
┌──────────┐   M       N   ┌─────────┐
│ EMPLOYEE │◄──────────────►│ PROJECT │
└──────────┘    WorksOn     └─────────┘
   (with Hours attribute)
```

---

### Example 3: Weak Entity Identification

**Problem:** Design an ER model for an Insurance Company:
- Policy has PolicyNumber, Type, Premium
- PolicyHolder has SSN, Name, Address
- Policy can have multiple Beneficiaries (Name, Relationship, Percentage)
- A beneficiary exists only for a policy

**Solution:**

**Step 1: Identify Strong and Weak Entities**
- **POLICY:** Strong entity (has PolicyNumber as PK)
- **POLICY_HOLDER:** Strong entity (has SSN as PK)
- **BENEFICIARY:** Weak entity (depends on POLICY)

**Step 2: Partial Key**
- BENEFICIARY partial key: BeneficiaryName
- Full key: {PolicyNumber, BeneficiaryName}

**Step 3: Relationships**
```
POLICY_HOLDER HOLDS POLICY (1:N)
- One policy holder can have multiple policies
- One policy belongs to one policy holder

POLICY HAS BENEFICIARY (1:N, identifying)
- One policy has multiple beneficiaries
- Beneficiary belongs to exactly one policy
```

**ER Diagram:**

```
┌──────────────────┐        ┌─────────────────┐
│  POLICY_HOLDER   │   1  N │     POLICY      │
├──────────────────┤◄───────┤─────────────────┤
│ SSN (PK)         │ Holds  │ PolicyNumber(PK)│
│ Name             │        │ Type            │
│ Address          │        │ Premium         │
└──────────────────┘        └────────┬────────┘
                                     │ 1
                                     │
                                 ┌───▼───┐
                                 ║  Has  ║  ← Identifying
                                 └───┬───┘
                                     │ N
                    ┌════════════════▼═════════════┐
                    ║      BENEFICIARY             ║
                    ╞══════════════════════════════╡
                    ║ BeneficiaryName (Partial Key)║
                    ║ Relationship                 ║
                    ║ Percentage                   ║
                    ╚══════════════════════════════╝

Full key of BENEFICIARY: {PolicyNumber, BeneficiaryName}
```

**Tables:**

```sql
POLICY_HOLDER(SSN PK, Name, Address)

POLICY(PolicyNumber PK, SSN FK, Type, Premium)

BENEFICIARY(PolicyNumber FK, BeneficiaryName, Relationship, Percentage)
  Primary Key: (PolicyNumber, BeneficiaryName)
```

---

### Example 4: Relationship Attributes

**Problem:** When should an attribute belong to a relationship vs an entity?

**Scenario:** Employee works on Project

```
EMPLOYEE(EmpID, Name, Salary, Department)
PROJECT(ProjectID, ProjectName, Budget)
```

**Question:** Where to place "Hours worked" attribute?

**Answer:**

**Analysis:**
- Hours worked depends on BOTH employee AND project
- Employee E1 works 20 hours on P1, 30 hours on P2
- Cannot store in EMPLOYEE (which hours?)
- Cannot store in PROJECT (which employee?)

**Solution: Relationship Attribute**

```
┌──────────┐   M       N   ┌─────────┐
│ EMPLOYEE │◄──────────────►│ PROJECT │
└──────────┘    WorksOn     └─────────┘
                 (Hours) ← Relationship attribute

WORKS_ON(EmpID FK, ProjectID FK, Hours)
  Primary Key: (EmpID, ProjectID)
```

**Rule:** If an attribute's value depends on the combination of entities in a relationship, it belongs to the relationship.

---

### Example 5: Complete Hospital ER Model

**Problem:** Design a Hospital Management System:
- Patients have ID, name, address, phone, DOB
- Doctors have ID, name, specialization, phone
- Patients are admitted (admission date, discharge date, diagnosis)
- Doctors treat patients during admission
- Hospital has departments (name, location)
- Doctors belong to departments
- Each admission is to a department

**Solution:**

```
┌──────────────┐                          ┌──────────────┐
│   PATIENT    │                          │    DOCTOR    │
├──────────────┤                          ├──────────────┤
│ PatientID PK │                          │ DoctorID PK  │
│ Name         │                          │ Name         │
│ Address      │                          │Specialization│
│ ((Phone))    │                          │ ((Phone))    │
│ DOB          │                          └──────┬───────┘
│ ...Age...    │                                 │ N
└──────┬───────┘                                 │
       │ M                                       │
       │                                         │
       │    ┌────────────────┐            ┌─────▼──────┐
       └────┤   ADMISSION    ├────────────┤  TREATS    │
            │  (AdmitDate,   │     1      │  (StartDt, │
            │   DischargeDt, │            │   EndDt)   │
            │   Diagnosis)   │            └────────────┘
            └────────┬───────┘                  M
                     │ N
                     │ 1
                ┌────▼────────┐
                │ DEPARTMENT  │
                ├─────────────┤
                │ DeptName PK │
                │ Location    │
                └─────────────┘

Relationships:
1. PATIENT admitted via ADMISSION (M:N with attributes)
2. ADMISSION to DEPARTMENT (N:1, total on admission side)
3. DOCTOR treats in ADMISSION (M:N with date range)
4. DOCTOR works in DEPARTMENT (N:1)
```

---

### Example 6: Ternary Relationship

**Problem:** A supplier supplies parts to projects. Model this using ER.

**Requirements:**
- Track which supplier supplies which part to which project
- Quantity supplied

**Solution:**

```
        ┌────────────┐
        │  SUPPLIER  │
        ├────────────┤
        │ SupplierID │
        │ Name       │
        └──────┬─────┘
               │ 1
               │
        ┌──────▼──────────┐
        │     SUPPLY      │  ← Ternary Relationship
        │   (Quantity)    │     with attribute
        └──────┬──────────┘
          ┌────┴────┐
          │ 1       │ 1
     ┌────▼────┐  ┌─▼────────┐
     │  PART   │  │ PROJECT  │
     ├─────────┤  ├──────────┤
     │ PartID  │  │ProjectID │
     │ Name    │  │ Name     │
     └─────────┘  └──────────┘

Cannot decompose into binary relationships!
(Supplier-Part) + (Part-Project) ≠ (Supplier-Part-Project)
```

**Table:**

```sql
SUPPLY(SupplierID FK, PartID FK, ProjectID FK, Quantity)
  Primary Key: (SupplierID, PartID, ProjectID)
```

---

### Example 7: Recursive Relationship

**Problem:** Model employee supervision where an employee can supervise multiple employees.

**Solution:**

```
┌──────────────┐
│   EMPLOYEE   │
├──────────────┤ ◄─┐
│ EmployeeID PK│   │
│ Name         │   │ N
│ Position     │   │
└──────────────┘   │
       ▲           │
       │ 1         │
       │           │
    Supervisor  Supervises
       └───────────┘

Roles:
- Supervisor (1 side)
- Supervisee (N side)
```

**Table:**

```sql
EMPLOYEE(EmployeeID PK, Name, Position, SupervisorID FK)
  -- SupervisorID references EMPLOYEE(EmployeeID)

Example:
EmpID  Name    Position      SupervisorID
101    Alice   Manager       NULL (top)
102    Bob     Developer     101 (Alice)
103    Carol   Developer     101 (Alice)
104    Dave    Tester        102 (Bob)
```

---

### Example 8: Participation Constraints

**Problem:** Model the following with correct participation:
- Every student must be enrolled in at least one course
- A course may have zero students (newly created courses)
- Every employee must work in exactly one department
- A department may have zero employees (new department)

**Solution:**

```
┌═══════════┐   M       N   ┌─────────┐
║  STUDENT  ║◄──────────────┤ COURSE  │
╚═══════════╝    Enrolls    └─────────┘
Double line = Total          Single line = Partial

Every student must enroll (total).
Course may have 0 students (partial).

┌═══════════┐   N       1   ┌────────────┐
║  EMPLOYEE ║◄──────────────┤ DEPARTMENT │
╚═══════════╝    WorksIn    └────────────┘
Double line = Total          Single line = Partial

Every employee must work in one department (total).
Department may have 0 employees (partial).
```

## 8. Practice Questions

### Basic Level

1. What is the difference between an entity and an entity set?
2. Draw ER notation for: simple attribute, composite attribute, multi-valued attribute, derived attribute.
3. What is a weak entity? Give two real-world examples.
4. Define cardinality constraints. List all four types.
5. What does total participation mean? How is it represented in ER diagrams?
6. Can a relationship have attributes? When should you use relationship attributes?
7. What is the difference between a strong entity and a weak entity?
8. Explain the concept of partial key with an example.
9. What is the degree of a relationship? Give examples of unary, binary, and ternary relationships.
10. How do you represent a primary key in an ER diagram?

### Intermediate Level

11. Design an ER model for a University System with: Students, Professors, Courses, Departments. Include appropriate cardinalities and participation constraints.
12. Model a Car Rental System: Cars, Customers, Rentals (with rental dates), Branches. Show weak entities if any.
13. For the relationship "Employee supervises Employee", draw the ER diagram and explain the roles.
14. Convert the following to ER: "A doctor treats many patients. A patient can be treated by multiple doctors. Track treatment start date and end date."
15. Design an ER model for an E-commerce system: Products, Customers, Orders, Order Items (weak entity).
16. When would you use a ternary relationship instead of three binary relationships? Provide an example.
17. Model a Banking System: Customers, Accounts, Transactions, Branches. A customer can have multiple accounts.
18. Design an ER diagram for a Movie Database: Movies, Actors, Directors, Studios. An actor can act in multiple movies; a movie can have multiple actors.
19. For a Conference Management System, model: Papers, Authors, Reviewers, Conferences. A paper has multiple authors, and a reviewer reviews multiple papers.
20. Create an ER model for a Social Media Platform: Users, Posts, Comments (weak), Likes. Show recursive relationship (User follows User).

### Advanced Level

21. Compare and contrast when to use relationship attributes vs entity attributes. Provide three scenarios.
22. Design a complete ER model for a Hospital Management System including: Patients, Doctors, Nurses, Appointments, Medications, Departments, Admissions.
23. Model an Airline Reservation System: Flights, Passengers, Reservations, Airports, Aircraft, Crew. Include all constraints.
24. For a Manufacturing System: Suppliers supply Parts to Projects. Model using a ternary relationship. Can this be decomposed into binary relationships? Why or why not?
25. Design an ER model for a University Course Registration System with constraints: students can register for at most 6 courses, a course can have at most 40 students, prerequisites for courses.

## 9. Common Misconceptions

### ❌ Misconception 1: "Every entity must have a primary key"
**✅ Reality:** Weak entities don't have their own primary key; they use a combination of owner's key and partial key.

### ❌ Misconception 2: "All relationships are binary"
**✅ Reality:** Relationships can be unary (recursive), binary, ternary, or n-ary.

### ❌ Misconception 3: "Relationship attributes can only exist in M:N relationships"
**✅ Reality:** While common in M:N, relationship attributes can exist in 1:N or 1:1 relationships. However, for 1:N and 1:1, they can be migrated to one of the entity sides.

### ❌ Misconception 4: "Derived attributes must be stored in the database"
**✅ Reality:** Derived attributes are NOT stored; they are computed from other attributes (e.g., Age from DOB).

### ❌ Misconception 5: "Multi-valued attributes create separate tables"
**✅ Reality:** During ER-to-relational mapping, multi-valued attributes become separate tables, but in the ER model, they are just represented differently (double oval).

### ❌ Misconception 6: "Total participation means 1:1 cardinality"
**✅ Reality:** Participation (total/partial) is about mandatory vs optional participation. Cardinality (1:1, 1:N, M:N) is about the number of instances. They are independent concepts.

### ❌ Misconception 7: "Weak entities always have M:N relationships with owner"
**✅ Reality:** Weak entities have 1:N identifying relationships with their owner (strong entity).

## 10. Quick Revision Notes

### Key Points to Remember

1. **Entity Types:**
   - Strong: Independent existence, has PK (rectangle)
   - Weak: Dependent, partial key (double rectangle)

2. **Attribute Types:**
   - Simple vs Composite
   - Single-valued vs Multi-valued
   - Stored vs Derived

3. **Cardinality:**
   - 1:1 (one-to-one)
   - 1:N (one-to-many)
   - M:N (many-to-many)

4. **Participation:**
   - Total: Must participate (double line)
   - Partial: Optional participation (single line)

5. **Weak Entity:**
   - Depends on strong entity
   - Partial key + Owner's key = Full key
   - Identifying relationship (double diamond)

6. **Relationship Degrees:**
   - Unary: Employee supervises Employee
   - Binary: Student enrolls Course
   - Ternary: Supplier supplies Part to Project

7. **Notation Cheat Sheet:**
   - Rectangle: Entity
   - Double Rectangle: Weak Entity
   - Diamond: Relationship
   - Double Diamond: Identifying Relationship
   - Oval: Attribute
   - Double Oval: Multi-valued Attribute
   - Dashed Oval: Derived Attribute
   - Underline: Primary Key
   - Dashed Underline: Partial Key

8. **When to Use What:**
   - M:N relationship → Relationship attributes common
   - 1:N relationship → FK in N side
   - Weak entity → When existence depends on another entity
   - Composite attribute → When need to access parts separately
   - Derived attribute → When value computable from others

## 11. Further Reading

### Recommended Topics for Deeper Understanding

1. **Enhanced ER Model (EER):**
   - Specialization and Generalization
   - Inheritance
   - Union types

2. **ER to Relational Mapping:**
   - Mapping strong entities
   - Mapping weak entities
   - Mapping relationships (1:1, 1:N, M:N)
   - Mapping multi-valued attributes

3. **Conceptual vs Logical vs Physical Design:**
   - ER model: Conceptual level
   - Relational schema: Logical level
   - Tables, indexes, storage: Physical level

4. **Alternative Notations:**
   - Chen Notation
   - Crow's Foot Notation
   - UML Class Diagrams
   - IDEF1X Notation

5. **Tools for ER Modeling:**
   - MySQL Workbench
   - Lucidchart
   - Draw.io
   - ER/Studio

### Practice Resources

- Design ER models for real-world systems (Library, Hospital, E-commerce)
- Convert ER diagrams to relational schemas
- Identify cardinalities and participation constraints in existing systems

---

**End of Chapter 07**
