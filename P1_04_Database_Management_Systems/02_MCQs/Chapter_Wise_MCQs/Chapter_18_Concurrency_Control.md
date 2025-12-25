# MCQs: Concurrency Control

## Level 1 — Basic
1) In strict 2PL, locks are released:
	A. Immediately after use  B. After commit/abort  C. Before commit  D. At random
	Answer: B
	Explanation: Strict 2PL holds all X-locks until commit to prevent cascading aborts.

2) Deadlocks are detected via:
	A. Precedence graph  B. Waits-for graph  C. Heuristics only  D. Buffer stats
	Answer: B
	Explanation: Cycles in waits-for graph indicate deadlocks.

3) MVCC avoids:
	A. Write skew  B. Dirty reads  C. Deadlocks always  D. Index scans
	Answer: B
	Explanation: Readers see a snapshot, avoiding dirty reads.

4) Phantom reads occur when:
	A. New rows appear matching a predicate within a transaction  B. Dirty pages  C. Lost update only  D. WAL truncation
	Answer: A
	Explanation: Range queries can see newly inserted rows on re-execution.

5) Predicate locks are needed to prevent:
	A. Deadlocks  B. Phantoms  C. Dirty reads  D. Non-repeatable reads
	Answer: B
	Explanation: Range/predicate locking prevents inserts into the scanned predicate.

## Level 2 — Intermediate
6) In wait-die, who aborts?
	A. Older aborts younger  B. Younger aborts if waiting for older  C. Always older  D. Always younger
	Answer: B
	Explanation: Non-preemptive; older waits, younger dies.

7) In wound-wait, who aborts?
	A. Older wounds younger  B. Younger wounds older  C. Neither  D. Both
	Answer: A
	Explanation: Preemptive; older forces younger to abort.

8) Next-key locks are used in:
	A. Snapshot isolation  B. Repeatable read in InnoDB  C. Read uncommitted  D. Oracle RC
	Answer: B
	Explanation: Prevent phantoms via key-range locking.

9) Timestamp ordering aborts a write if:
	A. ReadTS(X) > TS(T) or WriteTS(X) > TS(T)  B. Always  C. Never  D. Only on deadlock
	Answer: A
	Explanation: Prevents overwriting newer reads/writes.

10) OCC is best when:
	A. Contention high  B. Conflicts rare  C. Long transactions  D. Many writes
	Answer: B
	Explanation: Optimistic approaches shine under low conflict.

11) Under SI, write skew occurs because:
	A. Dirty reads allowed  B. Two writes to disjoint rows violate invariant  C. Locks too strict  D. No snapshots
	Answer: B
	Explanation: Each txn reads snapshot, writes disjoint rows; invariant spans rows.

12) SERIALIZABLE in PostgreSQL uses:
	A. 2PL  B. SSI (Serializable Snapshot Isolation)  C. Strict TO  D. OCC only
	Answer: B
	Explanation: Detects dangerous rw-dependency cycles to abort.

13) Phantom prevention with locks requires:
	A. Row locks only  B. Predicate/index-range locks  C. MVCC only  D. No locks
	Answer: B
	Explanation: Protect the entire scanned predicate region.

14) A waits-for edge T1→T2 means:
	A. T1 holds lock; T2 waiting for it  B. T2 holds; T1 waiting  C. Both waiting  D. Both hold
	Answer: B
	Explanation: Direction points from waiter to holder.

15) Two-phase locking guarantees:
	A. View serializability  B. Conflict serializability  C. No deadlocks  D. Snapshot isolation
	Answer: B
	Explanation: 2PL ensures conflict-serializable schedules.

## Level 3 — Advanced
16) Write skew fix without SERIALIZABLE:
	A. Ignore  B. Add materialized view  C. Add constraint/locking predicate to couple writes  D. Use READ UNCOMMITTED
	Answer: C
	Explanation: Enforce invariant via constraint or predicate locking.

17) Under SI, first-committer-wins means:
	A. First to start wins  B. First to commit wins if conflict; other aborts  C. Both commit  D. Both abort
	Answer: B
	Explanation: Conflicting writes cause one to abort at commit.

18) Phantom example involves:
	A. Update single row twice  B. Insert new matching row between two reads  C. Buffer flush  D. Checkpoint
	Answer: B
	Explanation: Newly inserted tuples meet predicate on re-read.

19) TO vs 2PL difference:
	A. TO uses timestamps, may abort more  B. 2PL never waits  C. TO creates deadlocks  D. 2PL uses no locks
	Answer: A
	Explanation: TO avoids deadlocks; 2PL can deadlock but less aborts (often).

20) OCC validation checks typically ensure:
	A. No reads  B. No writes  C. Read/write sets conflict-free w.r.t. committed txns  D. Only time
	Answer: C
	Explanation: Validation ensures no serialization anomalies with others.

21) STRICT 2PL vs RIGOROUS 2PL:
	A. Strict holds X until commit; rigorous holds S and X until commit  B. Same  C. Reverse  D. Neither holds locks
	Answer: A
	Explanation: Rigorous is stricter (all locks until commit).

22) Index-only scans with MVCC require:
	A. Visibility map / heap checks  B. No checks  C. Locks only  D. Hashes only
	Answer: A
	Explanation: Must ensure index tuple visible to snapshot.

23) Deadlock victim selection considers:
	A. Random only  B. Work done/resources  C. Alphabet  D. PID only
	Answer: B
	Explanation: Minimize wasted work by picking cheapest victim.

24) SSI aborts when it detects:
	A. Dirty pages  B. Dangerous structure (rw-dependency cycle)  C. Dead buffers  D. Hash collisions
	Answer: B
	Explanation: Ensures serializability under snapshot.

25) Predicate locking in Postgres is implemented via:
	A. Page locks only  B. Serializable predicate locks with index-range coverage  C. Heap-only  D. GIN only
	Answer: B
	Explanation: Protects scanned ranges to prevent phantoms.
