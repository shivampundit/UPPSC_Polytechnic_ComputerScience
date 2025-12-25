# Chapter 11: Relational Calculus

## 1. Chapter Objective
Master the declarative foundations of databases via Tuple Relational Calculus (TRC) and Domain Relational Calculus (DRC), understand safety/range restrictions, and translate to/from Relational Algebra and SQL.

## 2. Syllabus Coverage
- TRC and DRC syntax and semantics
- Free vs bound variables; quantifiers; predicates
- Safety and domain independence (finite results)
- Equivalence with Relational Algebra

## 3. Conceptual Introduction
Relational Calculus specifies what result is desired without prescribing how to compute it. As the logical foundation for SQL, it emphasizes predicates over relations, existential/universal quantification, and domain constraints ensuring safety.

## 4. Core Theory Explanation

### A. Tuple Relational Calculus (TRC)
Form: { t | P(t) } where t is a tuple variable and P is a predicate built from:
- Atomic formulas: R(t), t.A = u.B, t.A = c, comparisons
- Connectives: ∧, ∨, ¬
- Quantifiers: ∃u (exists), ∀u (for all)

Example schema:
```
STUDENT(StudentID, Name, Dept, GPA)
ENROLLMENT(StudentID, CourseID, Semester, Grade)
```

Query: Students enrolled in DBMS
```
{ t | STUDENT(t) ∧ ∃e (ENROLLMENT(e) ∧ e.StudentID = t.StudentID ∧ e.CourseID = 'DBMS') }
```

Projection to selected attributes:
```
{ <t.Name, t.GPA> | STUDENT(t) ∧ t.Dept='CS' ∧ t.GPA ≥ 9.0 }
```

### B. Domain Relational Calculus (DRC)
Form: { ⟨x1, x2, ...⟩ | P(x1, x2, ...) } where each xi ranges over domains

Example: Students enrolled in DBMS
```
{ ⟨sid, name⟩ | ∃cid ∃sem ∃g ( ENROLLMENT(sid, cid, sem, g) ∧ STUDENT(sid, name, d, x) ∧ cid='DBMS') }
```

### C. Safety / Range-Restricted Expressions
Unsafe calculus can produce infinite sets (e.g., numbers not in any relation). We require that free variables in the result are range-restricted by appearing in positive relational atoms or being functionally tied to such variables.

Intuition checks for safety:
- Every free variable’s values are drawn from existing tuples’ attributes
- No unbounded negation over infinite domains
- Equivalent SQL should be finite over finite DBs

### D. Expressive Power and Equivalence
Relational Algebra and safe Relational Calculus are equivalent in expressive power. This justifies implementing SQL via algebraic plans even when the source is calculus-like SQL.

### E. Common Patterns
1) Joins via shared variables
```
TRC: { t | STUDENT(t) ∧ ∃e (ENROLLMENT(e) ∧ e.StudentID=t.StudentID) }
```
2) Selection via predicates
```
TRC: { t | STUDENT(t) ∧ t.Dept='CS' ∧ t.GPA ≥ 9 }
```
3) Projection via output tuple layout
```
DRC: { ⟨name, dept⟩ | ∃sid ∃g ( STUDENT(sid, name, dept, g) ∧ g ≥ 9 ) }
```
4) Set difference via negation
```
TRC: { t | STUDENT(t) ∧ ¬∃e (ENROLLMENT(e) ∧ e.StudentID=t.StudentID) }
```
5) Division via universal quantification
```
Find students who enrolled in all courses in S(CourseID):
{ t | STUDENT(t) ∧ ∀c ( S(c) → ∃e (ENROLLMENT(e) ∧ e.StudentID=t.StudentID ∧ e.CourseID=c.CourseID) ) }
```

### F. Negation and Universals
Use ¬ and ∀ carefully to keep expressions safe. Universal quantification can often be rewritten using negation and ∃ (by standard logic equivalences) to facilitate translation to RA/SQL.

## 5. Definitions & Key Terminology
- Free variable: Appears in predicate and contributes to output
- Bound variable: Scoped by ∃ or ∀ inside predicate
- Range-restricted: Variable values constrained to finite relation domains
- Domain independence: Result depends only on relation contents, not infinite domains

## 6. Visual Learning
```
 Calculus (Predicates)  ─── logical equivalence ───  Algebra (Operators)
			 ∃, ∀, ∧, ¬                                  σ, π, ⨝, −, ÷
```

## 7. Worked Examples

### 7.1 TRC → SQL (Enrollments in 2024)
TRC:
```
{ t | STUDENT(t) ∧ ∃e (ENROLLMENT(e) ∧ e.StudentID=t.StudentID ∧ e.Semester LIKE '2024%') }
```
SQL:
```sql
SELECT DISTINCT s.*
FROM STUDENT s
JOIN ENROLLMENT e ON e.StudentID = s.StudentID
WHERE e.Semester LIKE '2024%';
```

### 7.2 DRC with Projection
DRC:
```
{ ⟨name⟩ | ∃sid ∃d ∃g ( STUDENT(sid, name, d, g) ∧ d='CS' ∧ g≥9 ) }
```
SQL:
```sql
SELECT DISTINCT Name FROM STUDENT WHERE Dept='CS' AND GPA>=9.0;
```

### 7.3 Division via Universals
Problem: Students who took all core courses in CORE(CourseID)
TRC (universal):
```
{ t | STUDENT(t) ∧ ∀c ( CORE(c) → ∃e (ENROLLMENT(e) ∧ e.StudentID=t.StudentID ∧ e.CourseID=c.CourseID) ) }
```
RA approach: Use division or “not exists” rewriting in SQL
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

### 7.4 Safety Pitfall
Unsafe DRC:
```
{ ⟨x⟩ | ¬STUDENT(x, y, z, w) }  -- ranges over infinite x if domain infinite
```
Make safe by binding x to known domains or reframe as set difference of finite relations.

## 8. Practice Questions
- Write safe TRC/DRC for: students without enrollments; students whose GPA ranks top-10 (hint: use NOT EXISTS)
- Convert a universal DRC query to RA and SQL using double NOT EXISTS
- Identify free vs bound variables in given calculus expressions
- Discuss safety of expressions and propose safe rewrites

## 9. Common Misconceptions
- “Calculus is impractical” → It’s the formal basis of SQL semantics
- “Negation is always unsafe” → Unbounded negation is unsafe; range restriction enables safe negation
- “Universal quantifiers can’t be done in SQL” → Use NOT EXISTS pattern to emulate universals

## 10. Quick Revision
- TRC/DRC declare desired results with predicates and quantifiers
- Safety ensures finiteness; SQL aligns with safe calculus
- RA and safe RC are equivalent in expressive power

## 11. Resources
- Classic DB texts on Relational Calculus; safety and domain independence
- Research notes on equivalence proofs between RA and RC
