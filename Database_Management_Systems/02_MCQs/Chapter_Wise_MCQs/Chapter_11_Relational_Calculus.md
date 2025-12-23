# MCQs: Relational Calculus

## Level 1 — Basic
1) TRC is:
	A. Procedural  B. Declarative  C. File-based  D. Imperative
	Answer: B
	Explanation: Tuple Relational Calculus specifies what to retrieve, not how.

2) Safety ensures:
	A. Finite results  B. Faster storage  C. Better indexing  D. More joins
	Answer: A
	Explanation: Safe expressions guarantee finite output via range-restriction.

3) Domain calculus variables range over:
	A. Tables  B. Tuples  C. Attribute domains  D. Keys only
	Answer: C
	Explanation: DRC variables represent individual domain values.

4) Equivalence with RA holds under:
	A. Any expression  B. Safe expressions  C. Only TRC  D. Only DRC
	Answer: B
	Explanation: Safe calculus and relational algebra have equal expressive power.

5) Universal quantification often maps to:
	A. Projection  B. Union  C. Division  D. Selection
	Answer: C
	Explanation: "For all" queries (e.g., students in all courses) use division.

## Level 2 — Intermediate
6) Existential quantifier (∃) means:
	A. For all  B. There exists at least one  C. None  D. Universal
	Answer: B
	Explanation: ∃x P(x) true if P holds for some x.

7) Range-restricted expression means:
	A. Unbounded  B. Variables bound to finite relations  C. Infinite  D. No bounds
	Answer: B
	Explanation: Ensures finite result by restricting variable domains.

8) TRC query structure is:
	A. Procedural steps  B. {t | P(t)} where P is predicate  C. No structure  D. Only algebra
	Answer: B
	Explanation: Set-builder notation describes result tuples satisfying condition.

9) DRC advantage over TRC:
	A. More powerful  B. Closer to SQL SELECT list  C. Weaker  D. No advantage
	Answer: B
	Explanation: DRC's domain variables resemble SQL column selections.

10) Converting RA to calculus is:
	A. Impossible  B. Always possible for safe expressions  C. Only for joins  D. No conversion
	Answer: B
	Explanation: Codd proved equivalence between safe calculus and algebra.

## Level 3 — Advanced
11) Unsafe query example:
	A. {t | t ∈ R}  B. {t | t ∉ R}  C. Bounded query  D. Safe query
	Answer: B
	Explanation: Complement over infinite domain yields infinite result.

12) Implication (→) in calculus expresses:
	A. Conjunction  B. ∀x (P(x) → Q(x)) for universal conditions  C. Disjunction  D. Negation
	Answer: B
	Explanation: Universal quantification often uses implication.

13) SQL is based on:
	A. Pure algebra  B. Tuple calculus variant  C. Procedural code  D. No model
	Answer: B
	Explanation: SQL's declarative SELECT resembles tuple calculus.

14) Safety checking is:
	A. Trivial  B. Undecidable in general  C. Polynomial  D. Not needed
	Answer: B
	Explanation: General safety undecidable; practical systems use syntactic restrictions.

15) QBE (Query-By-Example) based on:
	A. Algebra  B. Domain calculus  C. Procedural  D. No model
	Answer: B
	Explanation: QBE is graphical language rooted in domain calculus.
