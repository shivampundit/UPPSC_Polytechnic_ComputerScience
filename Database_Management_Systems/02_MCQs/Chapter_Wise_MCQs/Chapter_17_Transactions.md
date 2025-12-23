# MCQs: Transaction Processing

## Level 1 — Basic
1) ACID's Isolation ensures:
	A. Durability  B. Concurrent execution appears serial  C. Constraints hold  D. Updates are atomic
	Answer: B
	Explanation: Isolation prevents interference between concurrent transactions.

2) Conflict serializability is checked via:
	A. Lock table  B. Precedence graph  C. WAL log  D. Histograms
	Answer: B
	Explanation: Acyclic precedence graph indicates conflict-serializable schedule.

3) Cascading aborts are prevented by:
	A. Strict 2PL  B. Read committed  C. Autocommit  D. MVCC always
	Answer: A
	Explanation: Strict 2PL holds exclusive locks until commit, preventing dirty reads.

4) ARIES redo/undo phases operate on:
	A. Catalog  B. Dirty pages  C. SQL parser  D. Buffer pool only
	Answer: B
	Explanation: ARIES recovery processes dirty page table and transaction table.

5) View serializability allows:
	A. Different final states but same read-from relationships  B. Same exact schedule  C. No reads  D. Only writes
	Answer: A
	Explanation: View serializability is less restrictive than conflict serializability.

## Level 2 — Intermediate
6) ACID stands for:
	A. Access Control  B. Atomicity, Consistency, Isolation, Durability  C. Application Data  D. No acronym
	Answer: B
	Explanation: Fundamental transaction properties ensuring reliability.

7) 2PL (Two-Phase Locking) has phases:
	A. Read, Write  B. Growing (acquire locks), Shrinking (release locks)  C. No phases  D. Random
	Answer: B
	Explanation: Once lock released, no new locks acquired in same transaction.

8) Deadlock detection uses:
	A. Indexes  B. Wait-for graph cycles  C. No detection  D. Timestamps only
	Answer: B
	Explanation: Cycle in wait-for graph indicates deadlock; victim aborted.

9) Timestamp Ordering (TO) assigns:
	A. Random numbers  B. Monotonic timestamps to transactions  C. No ordering  D. Keys
	Answer: B
	Explanation: TO orders transactions by timestamps to ensure serializability.

10) Optimistic Concurrency Control (OCC) validates:
	A. Never  B. At commit time for conflicts  C. Every read  D. No validation
	Answer: B
	Explanation: OCC assumes conflicts rare; validates before commit.

## Level 3 — Advanced
11) Rigorous 2PL:
	A. Releases early  B. Holds all locks until transaction ends  C. No locks  D. Shared only
	Answer: B
	Explanation: Rigorous 2PL delays all lock releases until commit/abort.

12) Phantom reads occur when:
	A. Fixed rows  B. New rows appear in range query re-execution  C. No reads  D. Single row
	Answer: B
	Explanation: INSERT by concurrent transaction creates phantoms.

13) Predicate locks prevent:
	A. Nothing  B. Phantoms by locking query predicate ranges  C. Deadlocks  D. All reads
	Answer: B
	Explanation: Locks logical predicate, not just existing rows.

14) MVCC (Multi-Version Concurrency Control):
	A. Single version  B. Maintains multiple tuple versions for non-blocking reads  C. Pessimistic  D. No concurrency
	Answer: B
	Explanation: Readers see snapshot; writers create new versions.

15) Write skew anomaly:
	A. Prevented by RR  B. Occurs under Snapshot Isolation, needs Serializable  C. No issue  D. Dirty read
	Answer: B
	Explanation: Concurrent writes violate constraint; SI permits, Serializable prevents.
