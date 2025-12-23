# MCQs: Relational Algebra

## Level 1 — Basic
1) Selection symbol is:
	A. π  B. σ  C. ρ  D. ×
	Answer: B
	Explanation: σ filters rows by predicate.

2) Projection symbol is:
	A. π  B. σ  C. ρ  D. ⨝
	Answer: A
	Explanation: π selects subset of columns.

3) Natural join:
	A. Joins on all common attributes  B. Cartesian product  C. Intersection  D. Union
	Answer: A
	Explanation: Natural join matches on attributes with the same name.

4) Division is useful for:
	A. Grouping  B. "For all" queries  C. Sorting  D. Aggregating
	Answer: B
	Explanation: Division captures universal quantification.

5) Cartesian product symbol:
	A. ×  B. ∪  C. −  D. ÷
	Answer: A
	Explanation: Forms the set of all pairs.

## Level 2 — Intermediate
6) Convert anti-join to RA:
	A. R ⨝ S  B. R − (R ⨝ S)  C. R ∪ S  D. π
	Answer: B
	Explanation: Rows in R without matches in S.

7) Rename operator is:
	A. ρ  B. π  C. σ  D. ⨝
	Answer: A
	Explanation: ρ renames relations/attributes.

8) Union requires:
	A. Union-compatibility (same arity/types)  B. Keys  C. Same PKs  D. Theta-join
	Answer: A
	Explanation: Attributes must match in count and domain.

9) Commutative operators include:
	A. Join and union  B. Selection and projection  C. Difference  D. Rename
	Answer: A
	Explanation: Join (with symmetric predicate) and union are commutative.

10) Associative operators include:
	A. Join and union  B. Selection only  C. Difference  D. Projection
	Answer: A
	Explanation: Enables reordering for optimization.

## Level 3 — Advanced
11) RA for “students with all core courses” uses:
	A. Division  B. Union  C. Intersection  D. Projection only
	Answer: A
	Explanation: Division expresses universal conditions.

12) Push selections/projections:
	A. Later for speed  B. Early to reduce intermediate size  C. No effect  D. After joins only
	Answer: B
	Explanation: Classic heuristic in algebraic optimization.

13) Outer join in extended RA:
	A. Requires extended operators  B. Basic RA only  C. Not representable  D. Use difference only
	Answer: A
	Explanation: Extended algebra adds left/right/full outer join.

14) Duplicate elimination in bag algebra via:
	A. δ (dedup)  B. γ  C. ρ  D. θ
	Answer: A
	Explanation: δ removes duplicates in bag semantics.

15) Grouping/aggregation often denoted by:
	A. γ  B. δ  C. β  D. α
	Answer: A
	Explanation: γ with grouping attributes and aggregate functions.
