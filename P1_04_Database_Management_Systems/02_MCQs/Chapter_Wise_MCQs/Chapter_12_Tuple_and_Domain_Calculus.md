# MCQs: Tuple and Domain Calculus

## Level 1 — Basic
1) Tuple Relational Calculus (TRC) is:
	A. Procedural  B. Declarative, specifies result set  C. Imperative  D. No queries
	Answer: B
	Explanation: TRC uses logical formulas to describe desired tuples.

2) TRC variable ranges over:
	A. Attributes  B. Tuples of relations  C. Domains  D. Tables
	Answer: B
	Explanation: Variables represent tuples; predicates filter qualifying tuples.

3) Domain Relational Calculus (DRC) variables range over:
	A. Tuples  B. Attribute domains  C. Relations  D. Keys
	Answer: B
	Explanation: DRC variables represent individual domain values.

4) Safety in calculus ensures:
	A. Fast execution  B. Finite result sets  C. No constraints  D. Infinite results
	Answer: B
	Explanation: Safe expressions guarantee finite output by range-restriction.

5) Existential quantifier (∃) means:
	A. For all  B. There exists at least one  C. None  D. Uniqueness
	Answer: B
	Explanation: ∃x P(x) is true if P holds for some x.

## Level 2 — Intermediate
6) Universal quantifier (∀) means:
	A. Some exist  B. For all, property holds  C. None  D. Optional
	Answer: B
	Explanation: ∀x P(x) true if P holds for every x in domain.

7) TRC query to find students in CS dept:
	A. {t | ∃s (s ∈ STUDENT ∧ s.dept = 'CS')}  B. {t | t ∈ STUDENT ∧ t.dept = 'CS'}  C. Both valid  D. Neither
	Answer: B
	Explanation: Simple selection on STUDENT tuples where dept attribute equals 'CS'.

8) DRC query for same (students in CS):
	A. {<n, a, d> | <n, a, d> ∈ STUDENT ∧ d = 'CS'}  B. {t | t.dept = 'CS'}  C. Cannot express  D. Only TRC
	Answer: A
	Explanation: DRC specifies domain variables for name, age, dept; filters dept='CS'.

9) Range-restricted expression:
	A. Unbounded  B. All variables bound to finite relations  C. Infinite  D. No restrictions
	Answer: B
	Explanation: Range restriction ensures variables iterate over finite sets.

10) Equivalence between TRC and DRC:
	A. Not equivalent  B. Equivalent under safety  C. DRC more powerful  D. No relation
	Answer: B
	Explanation: Safe TRC and safe DRC have same expressive power as relational algebra.

## Level 3 — Advanced
11) TRC for "students taking all courses":
	A. Simple selection  B. Universal quantification ∀c ∈ COURSE ∃e (...)  C. No expression  D. Only algebra
	Answer: B
	Explanation: Division pattern: for all courses, there exists enrollment by student.

12) DRC existential example:
	A. ∀  B. {<s> | ∃c, g (<s, c, g> ∈ ENROLLMENT)}  C. No quantifiers  D. Universal only
	Answer: B
	Explanation: Finds students enrolled in at least one course via existential.

13) Implication (→) in TRC often expresses:
	A. Conjunction  B. Conditional, ∀x (P(x) → Q(x))  C. Disjunction  D. Negation
	Answer: B
	Explanation: Universal "for all P, Q holds" uses implication.

14) Unsafe query example:
	A. {t | t ∈ STUDENT}  B. {t | t ∉ STUDENT}  C. Bounded  D. Safe
	Answer: B
	Explanation: Complement over infinite domain yields infinite result.

15) TRC and algebra equivalence (Codd's theorem):
	A. Not equivalent  B. Safe TRC = Relational Algebra  C. TRC weaker  D. No proof
	Answer: B
	Explanation: Codd proved safe calculus and algebra have equal expressive power.

16) Negation (¬) in TRC:
	A. Not allowed  B. Permitted, must ensure safety  C. Always safe  D. No effect
	Answer: B
	Explanation: Negation can cause unsafe expressions if not range-restricted.

17) DRC query for join:
	A. Cannot express  B. {<s, c> | ∃g (<s, c, g> ∈ ENROLLMENT)}  C. Only TRC  D. No joins
	Answer: B
	Explanation: Projects student and course from enrollment relation.

18) Converting RA selection to TRC:
	A. {t | t ∈ R ∧ P(t)}  B. No conversion  C. Procedural only  D. Complex
	Answer: A
	Explanation: TRC selection: filter tuples t from R satisfying predicate P.

19) Converting RA projection to TRC:
	A. Cannot  B. {t.A, t.B | t ∈ R}  C. Only DRC  D. No projection
	Answer: B
	Explanation: Extracts specified attributes from tuples.

20) Converting RA join to TRC:
	A. No join  B. {t | ∃s ∈ R ∃r ∈ S (s.A = r.A ∧ ...)}  C. Only algebra  D. Impossible
	Answer: B
	Explanation: Existential quantifiers over joined relations with join condition.

21) DRC advantage:
	A. No advantage  B. Closer to SQL syntax  C. Only procedural  D. Weaker
	Answer: B
	Explanation: DRC resembles SQL's SELECT list of attributes.

22) TRC advantage:
	A. Weaker  B. More intuitive for tuple-oriented thinking  C. No queries  D. Only joins
	Answer: B
	Explanation: TRC natural for describing result tuples matching conditions.

23) Safety check complexity:
	A. Trivial  B. Undecidable in general; restricted syntax ensures safety  C. Polynomial  D. No check needed
	Answer: B
	Explanation: General safety undecidable; practical systems use syntactic restrictions.

24) QBE (Query-By-Example) based on:
	A. Relational algebra  B. Domain calculus  C. Procedural  D. No model
	Answer: B
	Explanation: QBE is graphical query language rooted in domain calculus.

25) SQL as calculus:
	A. Purely procedural  B. Declarative, resembles tuple calculus  C. No relation  D. Algebra only
	Answer: B
	Explanation: SQL's declarative SELECT maps to calculus; optimizer converts to algebra.
