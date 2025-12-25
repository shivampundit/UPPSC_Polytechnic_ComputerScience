# Chapter 16: Object-Oriented Databases (OODBMS)

## 1. Chapter Objective
Understand object identity, persistence, inheritance, and query models in OODBMS, compare with relational/ORDBMS, and evaluate when OODBs are preferable to ORMs over RDBMS.

## 2. Syllabus Coverage
- Object model: classes, objects, OIDs, encapsulation, inheritance, polymorphism
- Persistence: orthogonal persistence, reachability, persistence by reference
- Object Query Languages (OQL), navigational vs declarative access
- Comparisons: OODBMS vs ORDBMS vs RDBMS; impedance mismatch

## 3. Conceptual Introduction
OODBMS natively store objects with identity (OID) and support navigational access (following references). They align naturally with OO languages, reducing impedance mismatch (e.g., no joins for common traversals), but trade off standardization and mature tooling found in RDBMS.

## 4. Core Theory Explanation

### A. Object Identity (OID)
- Distinct from value equality; objects maintain identity across updates
- Enables cycles and shared references without duplication

### B. Persistence Models
- Orthogonal persistence: object lifetime independent of program execution
- Reachability-based: objects reachable from roots become persistent
- Persistence by class: certain classes are persistent

### C. Inheritance and Polymorphism
- Subclasses extend/override superclass behavior; queries may be polymorphic

### D. OQL (Object Query Language)
- SQL-like syntax over objects/collections
```sql
SELECT s.name FROM students s WHERE s.gpa >= 9.0;
```

### E. ORDBMS vs OODBMS vs ORM
- ORDBMS: relational core with object features (UDTs, methods, inheritance)
- OODBMS: object-native storage with OIDs, direct references
- ORMs: mapping layer over RDBMS; solves many but not all impedance issues

## 5. Definitions & Key Terminology
- OID: Object Identity distinct from value equality
- Orthogonal persistence: persistence independent of program reachability
- Navigational access: follow object references directly rather than joining

## 6. Visual Learning
```
Class: Person
	fields: name, dept
Class: Student extends Person
	fields: gpa
Student ──[advisedBy]──> Professor
```

## 7. Worked Examples

### 7.1 CAD Models
- Complex hierarchies (assemblies, parts), shared subcomponents, versioned designs
- OODBMS handles shared references (OIDs) and navigations efficiently

### 7.2 ORDBMS Features (PostgreSQL example)
```sql
-- Composite type & table
CREATE TYPE point_2d AS (x float, y float);
CREATE TABLE shape (id int primary key, center point_2d);
```

## 8. Practice Questions
- Choose between OODBMS and ORM for a game engine asset graph; justify
- Discuss OID vs surrogate keys; pros/cons for caching and equality
- Model polymorphic queries across class hierarchies

## 9. Common Misconceptions
- “OODBMS remove all complexity” → They shift complexity; standard SQL ecosystem is vast
- “ORMs are equivalent to OODBMS” → ORMs cannot provide OIDs or navigational storage semantics

## 10. Quick Revision
- OIDs, persistence models, navigational vs declarative access
- ORDBMS and ORMs bridge gaps but with different trade-offs

## 11. Resources
- ODMG standards, object database literature, vendor docs
