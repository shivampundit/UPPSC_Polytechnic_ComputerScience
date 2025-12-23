# Chapter 08: Enhanced ER (EER) Modeling

## 1. Chapter Objective
Model complex domains using Enhanced Entity-Relationship constructs: specialization/generalization, inheritance constraints (disjoint/overlapping, total/partial), categories (union types), and aggregation; then map these designs to relational schemas effectively.

## 2. Syllabus Coverage
- EER extensions: ISA hierarchies, constraints, categories, aggregation
- Inheritance of attributes/relationships; attribute/relationship constraints
- EER to relational mapping strategies and trade-offs
- Design patterns: shared subtypes, multiple inheritance, weak entities

## 3. Conceptual Introduction
Classic ER handles entities, relationships, and attributes. Real domains frequently require “is-a” hierarchies (e.g., Employee is a Professor or Admin), overlapping roles (Doctor can also be Researcher), and higher-level abstractions (treating a relationship as an entity). EER adds these capabilities while preserving semantic clarity.

Analogy: Think of EER as adding “object-oriented” flavor to ER—subclasses (specializations), superclasses (generalizations), inherited properties, and multiple roles for the same individual.

## 4. Core Theory Explanation

### A. Specialization and Generalization
- Specialization: Top-down; begin with a superclass and create more specific subclasses
- Generalization: Bottom-up; observe common features of multiple classes to form a superclass

Notation (ISA):
```
					Person
						│ ISA
		 ┌──────┴────────┐
	Student          Employee
```

### B. Inheritance Constraints
1) Disjoint vs Overlapping
	 - Disjoint: an entity belongs to at most one subclass
	 - Overlapping: an entity may simultaneously belong to multiple subclasses

2) Total vs Partial participation
	 - Total: every superclass instance must be in at least one subclass
	 - Partial: some superclass instances may be in no subclass

Examples:
```
Employee {total, disjoint} → {Professor, Admin}
Person {partial, overlapping} → {Student, Employee}
```

### C. Attribute/Relationship Inheritance
- Subclasses inherit all attributes and relationships of the superclass
- Subclasses may add specific attributes and participate in additional relationships

### D. Categories (Union Types)
- A category (union) is a subclass whose superclass is the union of two or more entity sets
- Example: “Owner” may be a Person or a Company
```
	 Person         Company
			\            /
			 \          /
				\        /
				 \      /
					└────┬┘
							Owner  (Category)
```

### E. Aggregation (Treat relationship as higher-level entity)
- Used when a relationship itself participates in another relationship
- Example: “Teaches(Student, Course)” aggregated to relate with “Program”
```
Student ── Teaches ── Course   )─┐
					(aggregation)          ├─> CoveredIn ── Program
																	└─────────────┘
```

### F. Multiple Inheritance
- A subclass may inherit from more than one superclass (with care)
- Resolve attribute name clashes and semantics explicitly

## 5. Definitions & Key Terminology
- Specialization/Generalization: Top-down vs bottom-up hierarchy formation
- Disjoint/Overlapping: Mutual exclusivity vs simultaneous membership
- Total/Partial: Mandatory vs optional subclass participation
- Category/Union: Subclass with multiple superclasses from distinct entity sets
- Aggregation: Abstract a relationship into a higher-level entity for modeling
- Weak Entity: Entity that cannot be identified without another (owner) entity

## 6. Visual Learning
```
							Vehicle {total, disjoint}
										 │
						 ┌───────┴────────┐
						Car             Bike
						│                 │
			(seats, fuel)      (isElectric)

	 Rental (Date, Price)
				▲         ▲
				│         │
			Car       Customer

	 Owner (Category): Person ∪ Company
	 Person(id, name)    Company(cid, name)
					\             /
					 \           /
						\         /
						 \       /
							 Owner(OwnerId, type)
```

## 7. Worked Examples

### 7.1 University EER
```
Person(uid, name, email)
	ISA {partial, overlapping}
	├── Student(roll, program)
	└── Employee(empid, dept)
					ISA {partial, disjoint}
					├── Professor(title)
					└── Admin(role)

Relationships:
Enrolls(Student, Course, semester, grade)
Teaches(Professor, Course, semester)
Advises(Professor, Student)
```

Mapping strategies (see §8): choose per constraints and query patterns.

### 7.2 Banking EER with Category
```
Account(acc_no, balance)
Customer(cid, name)
Company(coid, name)
Owner (Category) := Customer ∪ Company
Owns(Owner, Account, share)
```

### 7.3 Aggregation Example
```
Doctor ── Treats ── Patient
	|                     |
	|                     |  aggregated Treats participates in AssignedTo
	└────────────── AssignedTo ─────────── Ward
```

## 8. EER to Relational Mapping

### A. Single Table Inheritance (Type attribute)
- One table for superclass and all subclasses; add nullable columns for subclass-specific attributes; add `type` discriminator
- Pros: Simple joins; fewer tables
- Cons: Many NULLs; constraints per subclass harder
```sql
CREATE TABLE PERSON (
	uid INT PRIMARY KEY,
	name VARCHAR(100),
	email VARCHAR(200),
	type CHAR(1) CHECK (type IN ('S','E','P','A')), -- Student, Employee, Professor, Admin
	roll VARCHAR(20),   -- Student only
	program VARCHAR(50),
	empid INT,          -- Employee only
	dept VARCHAR(50),
	title VARCHAR(50),  -- Professor only
	role  VARCHAR(50)   -- Admin only
);
```

### B. Class Table Inheritance (One table per class)
- One table for superclass and one for each subclass with 1:1 PK/FK link
- Pros: Clear constraints; minimal NULLs; good normalization
- Cons: Joins across tables
```sql
CREATE TABLE PERSON (
	uid INT PRIMARY KEY,
	name VARCHAR(100), email VARCHAR(200)
);
CREATE TABLE STUDENT (
	uid INT PRIMARY KEY REFERENCES PERSON(uid),
	roll VARCHAR(20), program VARCHAR(50)
);
CREATE TABLE EMPLOYEE (
	uid INT PRIMARY KEY REFERENCES PERSON(uid),
	empid INT, dept VARCHAR(50)
);
CREATE TABLE PROFESSOR (
	uid INT PRIMARY KEY REFERENCES EMPLOYEE(uid),
	title VARCHAR(50)
);
CREATE TABLE ADMIN (
	uid INT PRIMARY KEY REFERENCES EMPLOYEE(uid),
	role VARCHAR(50)
);
```

### C. Concrete Table Inheritance (Separate tables per subclass only)
- No table for superclass; each subclass has all fields (duplicate common attrs)
- Pros: Simple queries when subclass known
- Cons: Redundant columns; updates need care
```sql
CREATE TABLE STUDENT (
	uid INT PRIMARY KEY, name VARCHAR(100), email VARCHAR(200),
	roll VARCHAR(20), program VARCHAR(50)
);
CREATE TABLE PROFESSOR (
	uid INT PRIMARY KEY, name VARCHAR(100), email VARCHAR(200),
	empid INT, dept VARCHAR(50), title VARCHAR(50)
);
```

### D. Disjoint/Overlapping Enforcement
- Disjoint: add CHECKs ensuring at most one subclass row exists (triggers) or use discriminator
- Overlapping: allow multiple subclass rows per uid; foreign key references enforce existence in superclass

### E. Total/Partial Enforcement
- Total: ensure each superclass row appears in ≥1 subclass (trigger or deferrable constraint)
- Partial: no additional constraint

### F. Categories (Union Types)
Options:
1) Superkey surrogate: Owner(id, type), with FK to Person(id) when type='P', to Company(id) when type='C' (enforce via triggers/checks)
2) Separate link tables: PersonOwner(id) and CompanyOwner(id), then Owns references either; or two Owns tables

### G. Aggregation
- Represent aggregated relationship as a table with its own surrogate key; use that key in the higher-level relationship
```sql
CREATE TABLE TEACHES (
	id BIGSERIAL PRIMARY KEY,
	prof INT NOT NULL REFERENCES PROFESSOR(uid),
	course VARCHAR(10) NOT NULL REFERENCES COURSE(code),
	semester VARCHAR(10) NOT NULL
);
CREATE TABLE COVERED_IN (
	teaches_id BIGINT REFERENCES TEACHES(id),
	program_id INT REFERENCES PROGRAM(id),
	PRIMARY KEY (teaches_id, program_id)
);
```

## 9. Practice Questions
- Level 1: Identify whether scenarios are disjoint/overlapping or total/partial
- Level 2: Map a given EER (with category) to relational using class-table inheritance
- Level 3: Enforce “total participation” without triggers in PostgreSQL (deferred constraints/RI tricks)

## 10. Common Misconceptions
- “Disjoint always equals total” → Orthogonal; a hierarchy can be disjoint and partial
- “Single table inheritance is always simpler” → Constraints and NULLs can complicate
- “Categories are just many-to-many” → Categories model union-of-entities; semantics differ

## 11. Quick Revision
- EER adds ISA, categories, aggregation
- Disjoint/overlapping and total/partial define subclass membership rules
- Three primary mapping strategies: single, class, concrete table inheritance
- Categories need extra enforcement (type-based FKs/checks)

## 12. Resources
- Elmasri & Navathe — EER modeling chapters
- Chen’s ER model, extensions, and notations
- PostgreSQL constraint/triggers; SQL standard constraints
