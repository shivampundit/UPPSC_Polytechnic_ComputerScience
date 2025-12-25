# MCQs: Database System vs File System

## Level 1 — Basic
1) Which feature primarily reduces redundancy?
	A. File permissions  B. Normalization  C. ACL  D. Compression
	Answer: B
	Explanation: Normalization reduces duplicates and anomalies.

2) Which is NOT a DBMS advantage?
	A. ACID  B. Declarative queries  C. Manual parsing  D. Recovery
	Answer: C
	Explanation: Manual parsing is a file-level burden.

3) Concurrency in DBMS is ensured by:
	A. File locks only  B. 2PL and MVCC  C. Backups  D. File journaling
	Answer: B
	Explanation: Transaction manager coordinates concurrency.

4) Data independence means:
	A. UI decoupled from DB  B. Logical/physical changes not breaking apps  C. Files have headers  D. Queries use indices
	Answer: B
	Explanation: Separation of concerns between levels.

5) A use case for file system over DBMS is:
	A. High-concurrency OLTP  B. Config files for a CLI tool  C. Banking transactions  D. University ERP
	Answer: B
	Explanation: Simple configuration files don’t need DBMS overhead.

## Level 2 — Intermediate
6) Recovery uses:
	A. Backups only  B. WAL (write-ahead logging)  C. No logging  D. Random writes
	Answer: B
	Explanation: WAL supports redo/undo after crashes.

7) Integrity constraints include:
	A. Primary/foreign keys, checks  B. File name rules  C. Folder permissions  D. None
	Answer: A
	Explanation: Declaratively enforce correctness.

8) Query optimization uses:
	A. Random plans  B. Cost-based/heuristics  C. Manual choice only  D. Fixed plan
	Answer: B
	Explanation: Optimizer explores plan space.

9) Buffer manager improves:
	A. CPU speed  B. Disk I/O by caching pages  C. Network speed  D. Logs only
	Answer: B
	Explanation: Cache reduces disk reads/writes.

10) Catalog stores:
	A. User emails  B. Metadata about schemas, indexes, stats  C. Backups  D. Queries only
	Answer: B
	Explanation: System tables support planning and enforcement.

## Level 3 — Advanced
11) Logical data independence means:
	A. Changing indexes breaks apps  B. Views can preserve contracts when base tables change  C. No schema changes allowed  D. Only rename columns
	Answer: B
	Explanation: Views hide structural changes from applications.

12) Physical independence example:
	A. Change page size ⇒ app breaks  B. Reorganize files ⇒ app unaffected  C. Remove columns ⇒ app unaffected  D. Rename tables arbitrarily ⇒ safe
	Answer: B
	Explanation: Physical layout changes do not affect SQL.

13) Without DBMS, referential integrity requires:
	A. Application logic  B. Automatic enforcement  C. OS hooks  D. None
	Answer: A
	Explanation: Files lack cross-file constraints.

14) DBMS provide security via:
	A. GRANT/REVOKE roles and privileges  B. OS only  C. App only  D. None
	Answer: A
	Explanation: Fine-grained data access control.

15) For analytics, DBMS provide:
	A. Window functions, grouping, joins  B. Only scans  C. No functions  D. JS only
	Answer: A
	Explanation: Rich SQL features enable analytics.
