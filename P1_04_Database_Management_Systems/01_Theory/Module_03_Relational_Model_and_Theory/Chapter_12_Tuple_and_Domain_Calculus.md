# Chapter 12: Tuple and Domain Calculus — Conversions and Equivalence

## 1. Chapter Objective
Translate between TRC/DRC and Relational Algebra/SQL, understand patterns for joins, set difference, universal conditions (division), and reason about safety when rewriting.

## 2. Syllabus Coverage
- Syntax recap of TRC and DRC
- Conversions: ∃ ↔ joins, ∀ ↔ division/NOT EXISTS, negation ↔ set difference
- Safety-preserving rewrites; domain independence

## 3. Introduction
TRC/DRC are two faces of the same declarative coin (tuple vs domain variables). For practical use, we convert these logical expressions into algebraic forms compiled to SQL and optimized by the DBMS.

## 4. Core Theory Explanation

### A. Existential Quantification → Joins
DRC:
```
{ ⟨name⟩ | ∃sid ∃d ∃g ( STUDENT(sid, name, d, g) ∧ d='CS' ) }
```
RA/SQL:
```sql
SELECT DISTINCT Name FROM STUDENT WHERE Dept='CS';
```

### B. Multiple Relations via Shared Variables
TRC:
```
{ t | STUDENT(t) ∧ ∃e ( ENROLLMENT(e) ∧ e.StudentID = t.StudentID ∧ e.CourseID='DBMS') }
```
RA:
```
π Name ( σ CourseID='DBMS' (STUDENT ⨝ ENROLLMENT) )
```

### C. Negation → Set Difference / NOT EXISTS
DRC:
```
{ ⟨sid⟩ | ∃n ∃d ∃g ( STUDENT(sid,n,d,g) ∧ ¬∃c ∃sem ∃gr ( ENROLLMENT(sid,c,sem,gr) ) ) }
```
SQL (NOT EXISTS):
```sql
SELECT s.StudentID
FROM STUDENT s
WHERE NOT EXISTS (
	SELECT 1 FROM ENROLLMENT e WHERE e.StudentID = s.StudentID
);
```

### D. Universal Quantification → Division / Double NOT EXISTS
DRC:
```
{ ⟨sid⟩ | ∀c ( CORE(c) → ∃sem ∃g ( ENROLLMENT(sid,c,sem,g) ) ) }
```
SQL:
```sql
SELECT s.StudentID
FROM STUDENT s
WHERE NOT EXISTS (
	SELECT 1 FROM CORE c
	WHERE NOT EXISTS (
		SELECT 1 FROM ENROLLMENT e
		WHERE e.StudentID = s.StudentID AND e.CourseID = c.CourseID
	)
);
```

### E. Division Operator Intuition
RA division `R(X,Y) ÷ S(Y)` returns X values paired with all Y in S. Implement via group-by and counts in SQL:
```sql
SELECT r.x
FROM R r
JOIN S s ON r.y = s.y
GROUP BY r.x
HAVING COUNT(DISTINCT r.y) = (SELECT COUNT(*) FROM S);
```

### F. Safety-Preserving Rewrites
- Bind all free variables via positive relational atoms
- Move negations inward and pair with bounded subqueries
- Replace universals with NOT EXISTS constructs

## 5. Definitions & Key Terminology
- Range restriction, domain independence, division, NOT EXISTS pattern

## 6. Visual Learning
```
	∃ joins  ───────────────▶  RA joins (⨝)
	¬ exists ───────────────▶  set difference / NOT EXISTS
	∀ over S ───────────────▶  division / double NOT EXISTS
```

## 7. Worked Examples

### 7.1 Convert TRC to RA and SQL
TRC:
```
{ t | STUDENT(t) ∧ t.GPA ≥ 9 ∧ ∃e (ENROLLMENT(e) ∧ e.StudentID=t.StudentID ∧ e.Semester LIKE '2025%') }
```
RA:
```
π Name ( σ GPA≥9 ∧ Semester LIKE '2025%' ( STUDENT ⨝ ENROLLMENT ) )
```
SQL:
```sql
SELECT DISTINCT s.Name
FROM STUDENT s JOIN ENROLLMENT e ON s.StudentID=e.StudentID
WHERE s.GPA>=9 AND e.Semester LIKE '2025%';
```

### 7.2 Convert universal DRC to RA/SQL
DRC:
```
{ ⟨sid⟩ | ∀c ( ELECTIVE(c) → ∃sem ∃g ENROLLMENT(sid,c,sem,g) ) }
```
SQL (counts):
```sql
SELECT e.StudentID
FROM ENROLLMENT e
JOIN ELECTIVE c ON e.CourseID = c.CourseID
GROUP BY e.StudentID
HAVING COUNT(DISTINCT e.CourseID) = (SELECT COUNT(*) FROM ELECTIVE);
```

### 7.3 Safe Negation Rewrite
Unsafe:
```
{ ⟨x⟩ | ¬P(x) }  -- unbounded domain
```
Safe rewrite if we restrict x to attrs:
```
{ ⟨x⟩ | ∃n ∃d ∃g ( STUDENT(x,n,d,g) ∧ ¬∃c ∃s ∃gr ENROLLMENT(x,c,s,gr) ) }
```

## 8. Practice Questions
- Translate DRC with universal condition to SQL using both NOT EXISTS and COUNT forms
- Determine if given expressions are safe; justify and rewrite
- Implement RA division using SQL group-by for a provided dataset

## 9. Common Misconceptions
- “Division is mandatory for universals” → Often replaceable by NOT EXISTS
- “Safety only matters theoretically” → Directly impacts whether SQL is finite and evaluable

## 10. Quick Revision
- ∃ maps to join; ¬ to set difference; ∀ to division/NOT EXISTS
- Ensure range restriction for free variables in calculus
- RA, TRC, DRC are equivalent in expressive power (under safety)

## 11. Resources
- Textbook discussions on RA division and calculus safety
- SQL patterns for set division and universal predicates
