# Solved Numerical Problems: DBMS

## 1) Attribute Closure and Keys
Given R(A,B,C,D,E) and FDs F={ A→B, B→C, CD→E }.
Find all candidate keys.

Step 1: Compute closures of promising sets.
- A+ = {A,B,C} (not all)
- D+ = {D} (not all)
- CD+ = {C,D,E}
- AD+ = closure of {A,D} = {A,D} ∪ {B,C} from A→B,B→C = {A,B,C,D}; with CD→E we need C and D to infer E; we have both, so add E ⇒ {A,B,C,D,E}.
Thus AD is a key.

Minimality: Remove A → {D}+ = {D} (not all); Remove D → {A}+ = {A,B,C} (not all). So AD is minimal.
Any other keys? Try AC: AC+ = {A,B,C} (no D,E). Try AE: AE+ = {A,B,C,E}? Need D to get E, so no. Try ABD: ABD+ includes A+ and D, giving {A,B,C,D} then E via CD→E? Need C and D: have both; so ABD is a superkey but not minimal (AD already key). Therefore only AD is a candidate key.

Answer: Candidate keys = {AD}

## 2) Minimal Cover
F={ A→BC, B→C, CD→E } → Find minimal cover.
1) Split RHS: { A→B, A→C, B→C, CD→E }
2) Remove extraneous LHS attrs: none extraneous in A or CD (C and D needed to imply E)
3) Remove redundant FDs: If we remove A→C, can A→C be derived? From A→B and B→C, yes. Remove A→C.
Minimal cover = { A→B, B→C, CD→E }.

## 3) BCNF Decomposition
R(StudentID, CourseID, Semester, Grade, Dept), FDs: (StudentID,CourseID,Semester)→Grade; CourseID→Dept.
BCNF violation: CourseID→Dept (CourseID not a key). Decompose:
R1(CourseID, Dept) and R2(StudentID, CourseID, Semester, Grade).
Lossless: Common attrs {CourseID}; CourseID→Dept in R1 means join is lossless.
Dependency preservation: (StudentID,CourseID,Semester)→Grade preserved in R2; CourseID→Dept in R1.

## 4) 3NF Synthesis
Given FDs: A→B, B→C, C→A over R(A,B,C,D).
Minimal cover: {A→B, B→C, C→A}. Relations from dependencies: R1(A,B), R2(B,C), R3(C,A). Add a relation containing a key covering all attributes; choose R4(A,D) with A key (A→B→C). Final: {R1(A,B), R2(B,C), R3(C,A), R4(A,D)}.

## 5) Conflict Serializability
Schedule S: T1: R(A) W(A), T2: R(A) W(A) interleaved as R1(A) R2(A) W1(A) W2(A).
Conflicts: R2(A) after W1(A) → edge T1→T2; W2(A) after W1(A) also conflict; no opposite edge; graph acyclic ⇒ conflict-serializable (order T1→T2).

## 6) Precedence Graph Construction
Given operations on A and B across T1, T2, T3, draw edges for any conflicting pair where the earlier op belongs to source txn and later to dest txn. Detect cycles via DFS; cycle present ⇒ not conflict-serializable.

## 7) Deadlock Detection
Lock table: T1 holds X(A), waiting S(B); T2 holds X(B), waiting S(A).
Waits-for graph: T1→T2 and T2→T1 ⇒ cycle. Pick victim (e.g., younger txn with fewer updates), abort, release locks, retry.

## 8) Isolation Phenomena Identification
Schedule shows T2 reading value written by T1 before commit ⇒ dirty read (prevented by RC). Re-read differing value after T2 commits ⇒ non-repeatable read (prevented by RR). Insertion visible only on re-execute of range ⇒ phantom (prevented by predicate locks/SER).

## 9) SQL Division via Counts
Find students who took all courses in CORE(CourseID):
```sql
SELECT e.StudentID
FROM ENROLLMENT e
JOIN CORE c ON e.CourseID = c.CourseID
GROUP BY e.StudentID
HAVING COUNT(DISTINCT e.CourseID) = (SELECT COUNT(*) FROM CORE);
```

## 10) Cost Estimation: Seek vs Scan
Table ENROLLMENT: N=1,000,000 rows; pages=50,000. Predicate selectivity s=0.1% (1e-3). Index on (CourseID, Semester).
- Seq scan cost ≈ 50,000 page reads
- Index seek cost: log_f(N) to find leaf + s×N row lookups; if clustered, contiguous fetch cheaper; estimate ≈ small multiple of 1,000 row reads + upper-level pages ⇒ far lower than scan.

## 11) B+ Tree Height Estimate
Page=8KB; key+ptr ~ 32B; fanout f≈8000/32≈250. N=1e6 leaf entries ⇒ h≈⌈log_250(1e6)⌉≈⌈2.5⌉=3. Tree height ~ 3 levels to leaves plus root.

## 12) Keyset Pagination Logic
Given sorted by (created_at desc, id desc), after last row (ts0,id0):
Predicate: `(created_at < :ts0) OR (created_at = :ts0 AND id < :id0)` ensures no duplicates/skips; index on (created_at desc, id desc).

## 13) MVCC Snapshot Visibility
Versions: V1(cts=10), V2(cts=20). T has snapshot_ts=15 → sees V1. T with snapshot_ts=25 → sees V2. Deletes create tombstone with dts; visible if dts > snapshot_ts.

## 14) OCC Validation Example
Txn T reads keys {A,B}; writes {C}. At validation, ensure no committed txn wrote A or B after T’s start (or after read), and no conflicts on C with concurrent commits, per chosen validation rules.

## 15) Predicate Locking to Avoid Phantoms
PostgreSQL SERIALIZABLE: SELECT ... WHERE x BETWEEN 10 AND 20 FOR SHARE; protects the predicate range; concurrent INSERT with x in [10,20] will block or abort to maintain serializability.

## 16) Minimal Cover Worked
R(A,B,C,D), F={ AB→C, A→B, B→D }.
Split RHS: { AB→C, A→B, B→D }. Remove extraneous A from AB→C? Check B→C derivable? From B→D and A→B, no C. From A→B and AB→C, AB required (A alone insufficient), so AB→C kept. Redundancy: Is B→D redundant? If removed, can D be derived from A? A→B; need B→D; thus keep.

## 17) 3NF vs BCNF Choice
Given F with non-key dependency X→Y that violates BCNF but keeping it preserves dependencies essential for enforcement, choose 3NF decomposition that preserves dependencies and is lossless.

## 18) Serializability Check (Example)
Schedule:
T1: R(A) W(A)
T2: R(A) W(A)
T3: R(B) W(B)
Edges: T1→T2 on A; T3 independent. Acyclic; serial order T1→T2 interleaved with T3 anywhere on B.

## 19) Write Skew Scenario
Constraint: At least one on-call doctor per night.
T1 reads both rows A(on),B(on); T2 reads A(on),B(on). T1 sets A(off); T2 sets B(off); both commit under SI ⇒ violation. Fix: SERIALIZABLE or constraint that couples rows, or SELECT FOR UPDATE on both.

## 20) Join Cardinality
|R|=100k with V(R,dept)=100; |S|=1M with V(S,dept)=100.
|R ⨝ S| ≈ 100k × 1M / 100 ≈ 1e9 rows (very large). Add selection s=0.01 on R reduces to 1e7. Index and pushdown critical.

## 21) Key Derivation in EER Mapping
Weak entity `OrderItem` identified by (OrderID, LineNo). If OrderID references `Order`, primary key of `OrderItem` is (OrderID, LineNo). Enforce ON DELETE CASCADE from `Order`.

## 22) Partition Key Selection (Cassandra)
For chat messages, PRIMARY KEY((room_id), ts). Hot partition if one room dominates. Mitigation: PRIMARY KEY((room_id, day_bucket), ts).

## 23) Window Function Numeric
Compute top-3 per dept:
```sql
SELECT * FROM (
	SELECT s.*, ROW_NUMBER() OVER (PARTITION BY dept ORDER BY gpa DESC) rn
	FROM student s
) t WHERE rn <= 3;
```
Explain complexity: requires sort per partition; index on (dept, gpa desc) can help.

## 24) Lossless Join (Chase Intuition)
Construct tableau with rows for R1 and R2; propagate equalities via FDs; if any row becomes all symbols from original tuple, lossless.

## 25) B+ Tree Height Change After Growth
If N grows by factor k, height increases by ~⌈log_f(k)⌉; with f large (e.g., 200+), height increments are rare.
