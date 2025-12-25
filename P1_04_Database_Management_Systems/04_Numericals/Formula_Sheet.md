# Formula/Rules Sheet: DBMS

## Functional Dependencies & Normalization
- Armstrong's Axioms:
	- Reflexivity: if Y ⊆ X then X → Y
	- Augmentation: if X → Y then XZ → YZ
	- Transitivity: if X → Y and Y → Z then X → Z
- Derived Rules:
	- Union: if X → Y and X → Z then X → YZ
	- Decomposition: if X → YZ then X → Y and X → Z
	- Pseudotransitivity: if X → Y and YZ → W then XZ → W
- Attribute Closure X+:
	1) S ← X
	2) For each FD A→B, if A ⊆ S then S ← S ∪ B
	3) Repeat until no change; S = X+
- Candidate Keys:
	- X is a key if X+ contains all attributes of R and no proper subset of X is a key.
- Minimal Cover Steps:
	1) Split RHS to single attributes
	2) Remove extraneous attributes from LHS
	3) Remove redundant FDs
- Lossless Join (Binary case): R1∩R2 → R1 or R2 (under FDs) ⇒ lossless; general case via chase

## Join Cardinality Estimation
- Base: |R ⨝ S| ≈ |R| × |S| / max(V(R,A), V(S,A)) for equi-join on A
- Selectivity s(p): fraction of tuples satisfying predicate p
- After selection: |σ_p(R)| = s(p) × |R|
- Projection with DISTINCT (set semantics): ≤ |R|
- Grouping: ≤ product of distinct values of group-by attributes

## Index & B+ Tree
- Fanout f ≈ floor(page_size / key_ptr_size)
- Height h ≈ ⌈log_f(N)⌉ where N = number of leaf entries
- Index Selectivity: sel = matching_keys / total_rows
- Composite Index Order: put highest-selectivity leading columns used in predicates

## Transaction & CC
- Conflict-serializable ⇔ precedence graph acyclic
- 2PL: acquire locks (growing), then release (shrinking); Strict 2PL holds X-locks until commit
- Wait-die: older waits, younger aborts; Wound-wait: older preempts younger
- Timestamp Ordering (TO):
	- Read(X) allowed if WriteTS(X) ≤ TS(T)
	- Write(X) allowed if ReadTS(X) ≤ TS(T) and WriteTS(X) ≤ TS(T)
- MVCC Snapshot Visibility: version visible if commit_ts ≤ snapshot_ts and not deleted before snapshot_ts

## Isolation Level Phenomena
- Dirty Read: read uncommitted writes
- Non-repeatable Read: re-read yields different value after another commit
- Phantom: re-executed range query returns new qualifying rows

## Cost Models (Simplified)
- Seq scan cost ≈ pages(R)
- Index seek + rows × cost_per_row (depends on clustering)
- Nested loop join: outer_rows × (index seek on inner + rows)
- Hash join: build(R) + probe(S)

## Set Division in SQL
|X such that X relates to all Y in S|:
```
GROUP BY X HAVING COUNT(DISTINCT Y) = (SELECT COUNT(*) FROM S)
```

## ARIES Recovery
- Analysis: find dirty pages, active txns
- Redo: repeat history from last checkpoint
- Undo: roll back losers using undo chains
