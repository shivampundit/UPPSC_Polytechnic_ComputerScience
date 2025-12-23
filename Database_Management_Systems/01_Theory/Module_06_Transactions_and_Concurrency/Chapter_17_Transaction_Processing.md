# Chapter 17: Transaction Processing

## 1. Chapter Objective
To master transaction processing concepts including ACID properties, transaction states, scheduling algorithms, serializability theory, and recovery mechanisms that ensure database reliability and consistency in multi-user environments.

## 2. Syllabus Coverage
* **Topic:** Transaction Processing
* **Module:** 06 (Transactions and Concurrency)
* **Key Areas:** ACID Properties, Transaction States, Schedules, Serializability, Conflict Serializability, View Serializability, Recovery

## 3. Conceptual Introduction
A transaction is a logical unit of work that accesses and possibly modifies database contents. Transaction processing ensures that database operations maintain consistency even when multiple users access data concurrently or when system failures occur.

* **The Big Picture:** Transactions are the foundation of reliable database systems. They ensure that even if a bank transfer fails midway (power outage), either the complete transfer happens or none of it does—money isn't lost or duplicated. This "all-or-nothing" guarantee is crucial for data integrity.

* **Real-World Analogy:** Think of a transaction like a business deal: transferring $100 from Account A to Account B involves two steps (debit A, credit B). Either both steps complete (deal done) or neither completes (deal cancelled). You can't have a partial deal where money leaves A but never reaches B. The database acts like a trusted mediator ensuring fair completion.

## 4. Core Theory Explanation

### A. Transaction Concepts

#### 1. What is a Transaction?

**Definition:** A transaction is a sequence of database operations (read/write) that is treated as a single logical unit of work.

**Example: Bank Transfer**

```sql
-- Transaction: Transfer $100 from Account A to Account B
BEGIN TRANSACTION;
  
  -- Read balance of Account A
  SELECT balance FROM accounts WHERE account_id = 'A' INTO :bal_a;
  
  -- Check sufficient funds
  IF :bal_a >= 100 THEN
    -- Debit Account A
    UPDATE accounts SET balance = balance - 100 WHERE account_id = 'A';
    
    -- Credit Account B
    UPDATE accounts SET balance = balance + 100 WHERE account_id = 'B';
    
    COMMIT;  -- Make changes permanent
  ELSE
    ROLLBACK;  -- Cancel transaction
  END IF;
```

**Transaction Operations:**
- **BEGIN TRANSACTION:** Start transaction
- **READ(X):** Read data item X from database
- **WRITE(X):** Write data item X to database
- **COMMIT:** Complete transaction successfully
- **ROLLBACK/ABORT:** Cancel transaction

#### 2. Transaction States

**State Transition Diagram:**

```
         BEGIN
           │
           ↓
    ┌─────────────┐
    │   ACTIVE    │ ← Transaction is executing
    └──────┬──────┘
           │
      ┌────┴────┐
      │         │
      ↓         ↓
┌──────────┐  ┌──────────┐
│ PARTIALLY│  │  FAILED  │ ← Error occurred
│COMMITTED │  └────┬─────┘
└────┬─────┘       │
     │             ↓
     │      ┌──────────┐
     │      │  ABORTED │ ← Rolled back
     │      └──────────┘
     ↓
┌──────────┐
│COMMITTED │ ← Successfully completed
└──────────┘
```

**States:**

1. **ACTIVE:**
   - Initial state when transaction begins execution
   - Transaction is currently executing operations

2. **PARTIALLY COMMITTED:**
   - After final operation executed
   - Waiting for commit confirmation
   - Changes not yet permanent

3. **COMMITTED:**
   - Transaction completed successfully
   - All changes made permanent
   - Cannot be undone

4. **FAILED:**
   - Transaction cannot proceed due to error
   - Examples: Division by zero, constraint violation, deadlock

5. **ABORTED:**
   - Transaction rolled back
   - Database restored to state before transaction
   - Can be restarted or abandoned

**Example:**

```
Transaction T1: Transfer $100 from A to B

Time  State              Operation
 0    ACTIVE             BEGIN
 1    ACTIVE             READ(A)
 2    ACTIVE             A = A - 100
 3    ACTIVE             WRITE(A)
 4    ACTIVE             READ(B)
 5    ACTIVE             B = B + 100
 6    ACTIVE             WRITE(B)
 7    PARTIALLY          (Last operation done)
      COMMITTED
 8    COMMITTED          COMMIT (permanent)

If error at time 4:
 4    FAILED             (Network error)
 5    ABORTED            ROLLBACK (undo changes)
```

### B. ACID Properties

The four essential properties that guarantee reliable transaction processing.

#### 1. Atomicity (All or Nothing)

**Definition:** A transaction is treated as a single, indivisible unit. Either all operations complete successfully, or none do.

**Example:**

```sql
-- Atomic transaction
BEGIN TRANSACTION;
  UPDATE accounts SET balance = balance - 100 WHERE id = 1;
  UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;

-- If system crashes after first UPDATE:
-- Both updates are rolled back (atomicity preserved)
```

**How Achieved:**
- **Write-Ahead Logging (WAL):** Log changes before applying
- **Shadow Paging:** Keep old version until commit
- **Rollback:** Undo operations if transaction fails

**Violation Example:**

```
Without Atomicity:
Time    Account A    Account B    Status
 0       $1000        $500        Initial
 1       $900         $500        Debit A
 [CRASH]
 2       $900         $500        Lost $100! ✗

With Atomicity:
Time    Account A    Account B    Status
 0       $1000        $500        Initial
 1       $900         $500        Debit A (logged)
 [CRASH]
 2       $1000        $500        Rolled back ✓
```

#### 2. Consistency (Correctness)

**Definition:** A transaction transforms the database from one consistent state to another consistent state, preserving all integrity constraints.

**Consistency Rules:**
- Primary key constraints
- Foreign key constraints
- Check constraints
- User-defined constraints

**Example:**

```sql
-- Constraint: Total money in system must remain constant

Initial State:
Account A: $1000
Account B: $500
Total: $1500 ✓ (Consistent)

Transaction:
Transfer $100 from A to B

After Transaction:
Account A: $900
Account B: $600
Total: $1500 ✓ (Still consistent)

If only debit occurred:
Account A: $900
Account B: $500
Total: $1400 ✗ (Inconsistent - violates rule)
```

**Who Ensures Consistency:**
- **Database:** Enforces integrity constraints
- **Application/Transaction:** Must be written correctly
- If transaction logic is flawed, database can't fix it

**Example of Programmer Responsibility:**

```sql
-- WRONG (violates consistency):
BEGIN TRANSACTION;
  UPDATE accounts SET balance = balance - 100 WHERE id = 1;
  -- Forgot to credit destination account!
COMMIT;
-- Database commits, but application logic is flawed

-- RIGHT (maintains consistency):
BEGIN TRANSACTION;
  UPDATE accounts SET balance = balance - 100 WHERE id = 1;
  UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

#### 3. Isolation (No Interference)

**Definition:** Concurrent transactions execute as if they run in isolation (no interference from other transactions).

**Problem Without Isolation:**

```
Transaction T1: Transfer $100 from A to B
Transaction T2: Transfer $50 from A to C

Time    T1                      T2              Account A
 0                                              $1000
 1      READ(A) → 1000
 2                              READ(A) → 1000
 3      A = 1000 - 100 = 900
 4                              A = 1000 - 50 = 950
 5      WRITE(A) ← 900                         $900
 6                              WRITE(A) ← 950  $950
 7      READ(B)...
 
Final: A = $950 (Should be $850!)
Lost Update: T1's debit was overwritten by T2
```

**With Isolation:**

```
Serialized execution (one after another):

Option 1: T1 then T2
 T1: A = 1000 - 100 = 900
 T2: A = 900 - 50 = 850
 Result: A = $850 ✓

Option 2: T2 then T1
 T2: A = 1000 - 50 = 950
 T1: A = 950 - 100 = 850
 Result: A = $850 ✓

Both orders give correct result!
```

**Isolation Levels** (Controlled by DBMS):
- READ UNCOMMITTED
- READ COMMITTED
- REPEATABLE READ
- SERIALIZABLE

(Discussed in Chapter 18: Concurrency Control)

#### 4. Durability (Permanence)

**Definition:** Once a transaction commits, its effects are permanent, even if system crashes immediately after.

**How Achieved:**
- Write-Ahead Logging (WAL)
- Force writes to disk before commit
- Database recovery procedures

**Example:**

```
Time    Transaction         Database      Log
 0      BEGIN               A=1000        [BEGIN T1]
 1      A = A - 100         A=900(mem)    [T1: A, 1000→900]
 2      COMMIT              A=900(mem)    [COMMIT T1]
 3      [CRASH]             Lost!         Persisted ✓
        
After Recovery:
- Read log: [T1: A, 1000→900], [COMMIT T1]
- Apply: A = 900
- Durability preserved ✓
```

**Without Durability:**

```
Time    Transaction         Database      Status
 0      BEGIN               A=1000
 1      A = A - 100         A=900(mem)
 2      COMMIT              A=900(mem)    User: "Success!"
 3      [CRASH]             A=1000(disk)  Lost change ✗
        
After Restart:
- A = 1000 (change lost!)
- User thinks transaction succeeded
- Data loss ✗
```

**Durability Guarantee:**
```
Transaction commits → Changes written to non-volatile storage
                    → Survives crashes
                    → Permanent
```

### C. Schedules and Serializability

#### 1. Schedule

**Definition:** A chronological sequence of operations from concurrent transactions.

**Notation:**
- **R_i(X):** Transaction T_i reads data item X
- **W_i(X):** Transaction T_i writes data item X
- **C_i:** Transaction T_i commits
- **A_i:** Transaction T_i aborts

**Example:**

```
Two Transactions:
T1: R1(A), W1(A), R1(B), W1(B), C1
T2: R2(A), W2(A), R2(B), W2(B), C2

Schedule S1 (Serial):
R1(A), W1(A), R1(B), W1(B), C1, R2(A), W2(A), R2(B), W2(B), C2
T1 completes, then T2 starts

Schedule S2 (Serial):
R2(A), W2(A), R2(B), W2(B), C2, R1(A), W1(A), R1(B), W1(B), C1
T2 completes, then T1 starts

Schedule S3 (Concurrent):
R1(A), W1(A), R2(A), W2(A), R1(B), W1(B), R2(B), W2(B), C1, C2
Operations interleaved
```

#### 2. Serial Schedule

**Definition:** A schedule where transactions execute one at a time without interleaving.

**Properties:**
- No concurrency
- Always produces correct results
- But poor performance (no parallelism)

**Example:**

```
Serial Schedule (T1 → T2):
┌─────────────────────────────────────────────┐
│ T1: R1(A) W1(A) R1(B) W1(B) C1              │
│                                 T2: R2(A) W2(A) R2(B) W2(B) C2
└─────────────────────────────────────────────┘
   └───────── T1 ──────────┘ └────── T2 ──────┘

No overlap → No interference → Correct ✓
```

**Number of Serial Schedules:**
- n transactions → n! serial schedules
- 2 transactions → 2! = 2 schedules
- 10 transactions → 10! = 3,628,800 schedules

#### 3. Serializable Schedule

**Definition:** A schedule that is equivalent to some serial schedule.

**Why Important:**
- Allows concurrent execution (performance)
- Guarantees correctness (equivalent to serial)
- Best of both worlds!

**Equivalence Types:**
1. **Conflict Equivalence** → Conflict Serializability
2. **View Equivalence** → View Serializability

#### 4. Conflict Serializability

**Conflicting Operations:**

Two operations **conflict** if:
1. They belong to different transactions
2. They access the same data item
3. At least one is a WRITE

**Conflict Types:**

```
┌──────────────┬─────────────┬───────────┐
│ Operations   │ Same Item?  │ Conflict? │
├──────────────┼─────────────┼───────────┤
│ R1(A), R2(A) │     Yes     │    No     │ Both reads
│ R1(A), W2(A) │     Yes     │    Yes    │ Read-Write
│ W1(A), R2(A) │     Yes     │    Yes    │ Write-Read
│ W1(A), W2(A) │     Yes     │    Yes    │ Write-Write
│ R1(A), R2(B) │     No      │    No     │ Different items
└──────────────┴─────────────┴───────────┘
```

**Conflict Equivalent Schedules:**

Two schedules are **conflict equivalent** if:
1. They have the same set of transactions and operations
2. Every pair of conflicting operations appears in the same order

**Example:**

```
Schedule S1:
R1(A), W1(A), R2(B), W2(B), R1(C), W1(C), R2(D), W2(D)

Schedule S2:
R2(B), W2(B), R1(A), W1(A), R2(D), W2(D), R1(C), W1(C)

Analysis:
- No conflicting operations (T1 accesses A, C; T2 accesses B, D)
- Different order, but no conflicts
- Conflict equivalent ✓
```

**Non-Conflict Equivalent:**

```
Schedule S3:
R1(A), W1(A), R2(A), W2(A)

Schedule S4:
R2(A), R1(A), W1(A), W2(A)

Conflicts:
- W1(A), R2(A): Order in S3: W1→R2, Order in S4: R2→W1 (different!)
- Not conflict equivalent ✗
```

**Testing Conflict Serializability: Precedence Graph**

**Algorithm:**
1. Create a node for each transaction
2. Draw edge Ti → Tj if Ti conflicts with Tj and Ti's operation comes first
3. If graph is **acyclic**, schedule is conflict serializable
4. Topological sort gives equivalent serial order

**Example 1: Conflict Serializable**

```
Schedule: R1(A), W1(A), R2(A), W2(A), R1(B), W1(B), R2(B), W2(B)

Conflicts:
- W1(A), R2(A): T1 → T2
- W1(A), W2(A): T1 → T2
- W1(B), R2(B): T1 → T2
- W1(B), W2(B): T1 → T2

Precedence Graph:
T1 → T2

Acyclic ✓ → Conflict Serializable
Equivalent Serial Order: T1, T2
```

**Example 2: Not Conflict Serializable**

```
Schedule: R1(A), W2(A), W1(A), R2(B), W1(B), W2(B)

Conflicts:
- R1(A), W2(A): T1 → T2
- W2(A), W1(A): T2 → T1  (cycle!)
- R2(B), W1(B): T2 → T1
- W1(B), W2(B): T1 → T2  (cycle!)

Precedence Graph:
T1 ⇄ T2 (cycle)

Cyclic ✗ → Not Conflict Serializable
```

#### 5. View Serializability

**Definition:** More relaxed than conflict serializability. Considers "final effect" rather than operation order.

**View Equivalent Schedules:**

Two schedules are **view equivalent** if:
1. **Initial Reads:** If Ti reads initial value of X in S1, Ti reads initial value of X in S2
2. **Intermediate Reads:** If Ti reads X written by Tj in S1, Ti reads X written by Tj in S2
3. **Final Writes:** If Ti writes final value of X in S1, Ti writes final value of X in S2

**Example:**

```
Schedule S1:
W1(A), W2(A), W3(A)

Schedule S2:
W2(A), W1(A), W3(A)

Conflict Equivalent? No (W1 and W2 order changes)

View Equivalent? Yes
- Initial reads: None
- Intermediate reads: None
- Final writes: W3(A) in both → Same final state ✓
```

**Blind Write Example:**

```
Schedule:
R1(A), W1(A), W2(A), R2(A), W2(A), C1, C2

T2's first W2(A) is a "blind write" (writes without reading)
- Overwrites T1's write
- But T2 reads A later and writes again

View Serializable: Yes (final effect same as T1→T2)
Conflict Serializable: No (W1(A), W2(A) conflict)

View Serializability ⊇ Conflict Serializability
```

**Testing View Serializability:**
- NP-complete problem (computationally hard)
- Conflict serializability is easier to test
- Most DBMSs use conflict serializability

### D. Recovery Techniques

#### 1. Why Recovery?

**Failure Types:**
1. **Transaction Failure:** Logical error, constraint violation
2. **System Crash:** Power failure, OS crash, hardware failure
3. **Disk Failure:** Head crash, disk corruption

**Recovery Goal:** Restore database to consistent state after failure.

#### 2. Write-Ahead Logging (WAL)

**Principle:** Log all changes BEFORE applying to database.

**Log Record Structure:**

```
┌──────────────────────────────────────────────┐
│ [Transaction ID, Data Item, Old Value,       │
│  New Value, Log Sequence Number]             │
└──────────────────────────────────────────────┘

Example:
[T1, A, 1000, 900, LSN=101]
[T1, B, 500, 600, LSN=102]
[COMMIT, T1, LSN=103]
```

**WAL Protocol:**

```
1. Generate log record
2. Write log record to disk (forced)
3. Update database (can be delayed)
4. Write COMMIT log record
5. Flush log to disk

Key: Log on disk BEFORE data on disk
```

**Recovery Process:**

```
After Crash:
1. Scan log from beginning
2. REDO: Reapply committed transactions
3. UNDO: Rollback uncommitted transactions
```

**Example:**

```
Log:
[BEGIN, T1]
[T1, A, 1000, 900]
[T1, B, 500, 600]
[COMMIT, T1]
[BEGIN, T2]
[T2, C, 300, 200]
[CRASH] ← System crashes here

Recovery:
- T1: Has COMMIT → REDO (reapply changes)
  - A = 900
  - B = 600
- T2: No COMMIT → UNDO (rollback changes)
  - C = 300 (restore old value)

Result: Database consistent ✓
```

#### 3. Checkpoints

**Problem:** Recovery scans entire log (slow for large logs).

**Solution:** Periodically create checkpoints.

**Checkpoint Process:**

```
1. Pause new transactions (briefly)
2. Force all log records to disk
3. Force all modified data to disk
4. Write CHECKPOINT record to log
5. Resume transactions

Checkpoint Record:
[CHECKPOINT, Active_Transaction_List]
```

**Recovery with Checkpoints:**

```
Log:
[BEGIN, T1]
[T1, A, 1000, 900]
[COMMIT, T1]
[CHECKPOINT, {T2, T3}] ← Last checkpoint
[T2, B, 500, 400]
[BEGIN, T4]
[T3, C, 300, 200]
[T4, D, 100, 50]
[CRASH]

Recovery:
1. Start from last CHECKPOINT
2. Redo/Undo only from checkpoint onward
3. T2, T3 were active at checkpoint → Check their status
4. T4 started after checkpoint → Check status

Much faster than scanning entire log!
```

**Checkpoint Frequency:**
- Too frequent: Performance overhead
- Too infrequent: Slow recovery
- Trade-off based on workload

#### 4. ARIES Recovery Algorithm

**ARIES:** Algorithm for Recovery and Isolation Exploiting Semantics

**Three Phases:**

**1. Analysis Phase:**
- Scan log forward from last checkpoint
- Determine which transactions were active at crash
- Identify which pages were dirty (modified but not written to disk)

**2. Redo Phase:**
- Scan log forward from last checkpoint
- Reapply ALL changes (even uncommitted ones)
- Restore database to state at crash time
- Rationale: Easier to redo everything, then undo uncommitted

**3. Undo Phase:**
- Scan log backward
- Rollback uncommitted transactions
- Restore consistent state

**Example:**

```
Log:
[BEGIN, T1]
[T1, A, 1000, 900]
[COMMIT, T1]
[CHECKPOINT]
[BEGIN, T2]
[T2, B, 500, 400]
[BEGIN, T3]
[T3, C, 300, 200]
[CRASH]

Analysis Phase:
- Last checkpoint: T1 committed
- Active at crash: T2, T3
- Dirty pages: B, C

Redo Phase:
- Redo T2: B = 400
- Redo T3: C = 200

Undo Phase:
- Undo T3: C = 300 (no COMMIT)
- Undo T2: B = 500 (no COMMIT)

Final State:
- A = 900 (T1 committed)
- B = 500 (T2 undone)
- C = 300 (T3 undone)
```

**Benefits of ARIES:**
- Repeatable history (redo all, then undo)
- Efficient (uses page LSN for redo)
- Handles all failure scenarios

#### 5. Shadow Paging

**Concept:** Maintain two page tables: current and shadow.

**Process:**

```
1. Initially: Shadow table = Current table (both point to same pages)
2. On update: Copy page, modify copy, update current table
3. On commit: Shadow table = Current table (atomic pointer switch)
4. On abort: Current table = Shadow table (discard changes)

┌─────────────┐     ┌─────────────┐
│   Shadow    │     │   Current   │
│  Page Table │     │  Page Table │
└──────┬──────┘     └──────┬──────┘
       │                   │
       ↓                   ↓
    Old Pages          New Pages (modified)
    
On Commit: Shadow ← Current
On Abort:  Current ← Shadow
```

**Advantages:**
- No undo logging needed
- Atomic commit (single pointer switch)
- Simple recovery

**Disadvantages:**
- Disk fragmentation
- High I/O for large transactions
- Difficult to support concurrent transactions

**Comparison: WAL vs Shadow Paging**

```
┌──────────────────┬──────────────┬──────────────────┐
│ Aspect           │ WAL          │ Shadow Paging    │
├──────────────────┼──────────────┼──────────────────┤
│ Logging          │ Required     │ Minimal          │
│ Commit Cost      │ Log flush    │ Pointer switch   │
│ Recovery Speed   │ Medium       │ Fast             │
│ Fragmentation    │ Low          │ High             │
│ Concurrency      │ Good         │ Poor             │
│ Used By          │ Most DBMSs   │ Few DBMSs        │
└──────────────────┴──────────────┴──────────────────┘

Most modern databases use WAL.
```

## 5. Definitions & Key Terminology

| Term | Definition |
| :--- | :--- |
| **Transaction** | Logical unit of work; sequence of operations |
| **ACID** | Atomicity, Consistency, Isolation, Durability |
| **Atomicity** | All or nothing execution |
| **Consistency** | Database remains in valid state |
| **Isolation** | Transactions don't interfere |
| **Durability** | Committed changes are permanent |
| **Schedule** | Sequence of operations from concurrent transactions |
| **Serial Schedule** | Transactions execute one at a time |
| **Serializable Schedule** | Equivalent to some serial schedule |
| **Conflict** | Two operations on same item, at least one write |
| **Conflict Serializability** | Schedule conflict-equivalent to serial schedule |
| **Precedence Graph** | Graph to test conflict serializability |
| **View Serializability** | Schedule view-equivalent to serial schedule |
| **WAL** | Write-Ahead Logging; log before data |
| **Checkpoint** | Point in log for faster recovery |
| **ARIES** | Analysis, Redo, Undo recovery algorithm |

## 6. Visual Learning 🎨

### 📊 ACID Properties

```
        ┌──────────────────────────────┐
        │         ACID                 │
        └────────────┬─────────────────┘
                     │
        ┌────────────┴────────────┐
        │                         │
        ↓                         ↓
┌───────────────┐         ┌───────────────┐
│   ATOMICITY   │         │  CONSISTENCY  │
│ (All or None) │         │  (Correctness)│
└───────────────┘         └───────────────┘
        │                         │
        ↓                         ↓
┌───────────────┐         ┌───────────────┐
│   ISOLATION   │         │  DURABILITY   │
│ (Independent) │         │  (Permanent)  │
└───────────────┘         └───────────────┘
```

### 📊 Table 1: Transaction States

| State | Description | Next Possible States |
| :--- | :--- | :--- |
| **Active** | Executing | Partially Committed, Failed |
| **Partially Committed** | Last op executed | Committed, Failed |
| **Committed** | Completed successfully | None (final) |
| **Failed** | Error occurred | Aborted |
| **Aborted** | Rolled back | None (can restart) |

### 📊 Table 2: Conflict Types

| Operation 1 | Operation 2 | Same Item? | Conflict? |
| :--- | :--- | :---: | :---: |
| Read | Read | Yes | No |
| Read | Write | Yes | Yes |
| Write | Read | Yes | Yes |
| Write | Write | Yes | Yes |
| Any | Any | No | No |

### 📊 Table 3: Serializability Comparison

| Aspect | Conflict | View |
| :--- | :--- | :--- |
| **Strictness** | Stricter | More relaxed |
| **Testing** | Polynomial (fast) | NP-complete (hard) |
| **Used By** | Most DBMSs | Rare |
| **Relationship** | Conflict ⊆ View | View ⊇ Conflict |

## 7. Solved Examples

### Example 1: Testing ACID Properties

**Problem:** Does this transaction maintain ACID?

```sql
BEGIN TRANSACTION;
  UPDATE accounts SET balance = balance - 100 WHERE id = 1;
  UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

**Solution:**

**Atomicity:** ✓
- Both updates execute or neither
- If crash after first UPDATE, rollback restores A

**Consistency:** ✓
- Total money preserved: -100 + 100 = 0
- No money created or lost

**Isolation:** ✓ (assuming proper locking)
- Other transactions don't see intermediate state
- Either see both updates or neither

**Durability:** ✓
- After COMMIT, changes permanent
- Survives subsequent crashes

**Answer:** Yes, all ACID properties satisfied ✓

---

### Example 2: Precedence Graph

**Problem:** Is this schedule conflict serializable?

```
S: R1(A), W2(A), R3(A), W1(A), W2(B), R3(B)
```

**Solution:**

**Step 1: Identify conflicts**

```
Conflict Pairs:
1. R1(A), W2(A): T1 → T2
2. W2(A), R3(A): T2 → T3
3. W2(A), W1(A): T2 → T1 (cycle!)
4. R3(A), W1(A): T3 → T1
5. W2(B), R3(B): T2 → T3
```

**Step 2: Draw precedence graph**

```
    T1 ←─── T2 ───→ T3
     │              ↑
     └──────────────┘
     
Edges:
- T1 → T2 (from conflict 1)
- T2 → T3 (from conflicts 2, 5)
- T2 → T1 (from conflict 3) ← Creates cycle!
- T3 → T1 (from conflict 4)

Cycle: T1 → T2 → T1
```

**Step 3: Check for cycles**

Cyclic ✗

**Answer:** Not conflict serializable

---

### Example 3: WAL Recovery

**Problem:** Given this log, what's the database state after recovery?

```
Log:
[BEGIN, T1]
[T1, A, 100, 200]
[T1, B, 50, 75]
[COMMIT, T1]
[BEGIN, T2]
[T2, A, 200, 300]
[BEGIN, T3]
[T3, C, 10, 20]
[COMMIT, T3]
[T2, B, 75, 100]
[CRASH]

Initial State: A=100, B=50, C=10
```

**Solution:**

**Step 1: Classify transactions**
- T1: Has COMMIT → Committed
- T2: No COMMIT → Uncommitted (must undo)
- T3: Has COMMIT → Committed

**Step 2: Apply REDO (for committed)**
```
T1: A = 200, B = 75 (apply changes)
T3: C = 20 (apply changes)
```

**Step 3: Apply UNDO (for uncommitted)**
```
T2: 
  - Undo [T2, B, 75, 100]: B = 75 (restore old value)
  - Undo [T2, A, 200, 300]: A = 200 (restore old value)
```

**Final State:**
- A = 200 (T1's change, T2 undone)
- B = 75 (T1's change, T2 undone)
- C = 20 (T3's change)

**Answer:** A=200, B=75, C=20

---

### Example 4: Checkpoint Recovery

**Problem:** How many log records must be processed during recovery?

```
Log (1000 records total):
[Record 1-500: Various transactions]
[Record 501: CHECKPOINT, {T5, T6}]
[Records 502-1000: Various transactions]
[CRASH at record 1000]
```

**Solution:**

**Without Checkpoint:**
- Must process all 1000 records
- Scan entire log

**With Checkpoint:**
- Start from record 501 (last CHECKPOINT)
- Process only 501-1000 (500 records)
- 50% reduction in recovery time

**Answer:** Only 500 records (from checkpoint to crash)

---

### Example 5: View Serializability

**Problem:** Are these schedules view equivalent?

```
S1: W1(A), W2(A), W3(A)
S2: W2(A), W1(A), W3(A)
S3: W1(A), W3(A), W2(A)
```

**Solution:**

**View Equivalence Criteria:**
1. Initial reads: None (no reads)
2. Intermediate reads: None (no reads)
3. Final writes: Who writes the final value?

**Analysis:**

S1: Final write = W3(A)
S2: Final write = W3(A)
S3: Final write = W2(A) ← Different!

**S1 and S2:**
- Same final writer (T3)
- View equivalent ✓

**S1 and S3:**
- Different final writers (T3 vs T2)
- NOT view equivalent ✗

**Answer:** S1 and S2 are view equivalent; S1 and S3 are not.

---

### Example 6: Transaction State Transitions

**Problem:** A transaction executes these steps. Identify state at each point:

```
Time  Event
 0    BEGIN
 1    READ(A)
 2    WRITE(B)
 3    Network error occurs
 4    ROLLBACK initiated
 5    Rollback completed
```

**Solution:**

```
Time  Event               State
 0    BEGIN               ACTIVE
 1    READ(A)             ACTIVE
 2    WRITE(B)            ACTIVE
 3    Network error       FAILED
 4    ROLLBACK initiated  FAILED
 5    Rollback completed  ABORTED
```

**Answer:** ACTIVE → ACTIVE → ACTIVE → FAILED → ABORTED

---

### Example 7: Conflict Serializability with Multiple Items

**Problem:** Determine if S is conflict serializable:

```
S: R1(X), R2(X), W1(X), R1(Y), R3(Y), W2(X), W1(Y), W3(Y)
```

**Solution:**

**Conflicts:**
```
On X:
- R1(X), W1(X): None (same transaction)
- R2(X), W1(X): T2 → T1 ✗ (T1 writes after T2 reads)
- W1(X), W2(X): T1 → T2
- R2(X), W2(X): None (same transaction)

On Y:
- R1(Y), R3(Y): None (both reads)
- R1(Y), W1(Y): None (same transaction)
- R3(Y), W1(Y): T3 → T1
- R1(Y), W3(Y): T1 → T3 (cycle with above!)
- W1(Y), W3(Y): T1 → T3
```

**Precedence Graph:**
```
T1 ←── T2
 ↓ ↑
 T3
 
Edges:
- T2 → T1 (R2(X), W1(X))
- T1 → T2 (W1(X), W2(X))
- T3 → T1 (R3(Y), W1(Y))
- T1 → T3 (R1(Y), W3(Y))

Cycles:
- T1 → T2 → T1
- T1 → T3 → T1
```

**Answer:** Not conflict serializable (multiple cycles)

---

### Example 8: ARIES Recovery

**Problem:** Apply ARIES recovery for this log:

```
Log:
[BEGIN, T1]
[T1, A, 10, 20]
[CHECKPOINT]
[BEGIN, T2]
[T2, B, 30, 40]
[COMMIT, T2]
[BEGIN, T3]
[T3, C, 50, 60]
[T1, D, 70, 80]
[CRASH]

At crash: A=?, B=?, C=?, D=?
```

**Solution:**

**Phase 1: Analysis**
```
- Last checkpoint: After T1's first update
- Active at crash: T1, T3
- Committed: T2
```

**Phase 2: Redo**
```
Redo from checkpoint:
- T2: B = 40 (redo even though committed)
- T3: C = 60 (redo uncommitted)
- T1: D = 80 (redo uncommitted)

After redo: A=20, B=40, C=60, D=80
```

**Phase 3: Undo**
```
Undo uncommitted (backward):
- T1: D = 70 (undo latest)
- T3: C = 50 (undo)
- T1: A = 10 (undo first update)
```

**Final State:**
- A = 10 (T1 undone)
- B = 40 (T2 committed)
- C = 50 (T3 undone)
- D = 70 (T1 undone)

**Answer:** A=10, B=40, C=50, D=70

## 8. Practice Questions

### Basic Level

1. Define a transaction and list its operations.
2. What are the ACID properties? Explain each briefly.
3. Draw the transaction state transition diagram.
4. What is the difference between COMMIT and ROLLBACK?
5. Define a serial schedule. Why are they always correct?
6. What is a serializable schedule?
7. When do two operations conflict?
8. What is Write-Ahead Logging (WAL)?
9. What is the purpose of checkpoints in recovery?
10. List three types of database failures.

### Intermediate Level

11. Given schedule S: R1(A), W2(A), R1(B), W2(B). Draw the precedence graph and determine if conflict serializable.
12. Explain how atomicity is achieved using WAL.
13. A transaction T1 updates A and B, then crashes before commit. Describe recovery steps.
14. Compare conflict serializability and view serializability.
15. Given log: [BEGIN T1], [T1, X, 10, 20], [COMMIT T1], [BEGIN T2], [T2, Y, 30, 40], [CRASH]. What's the final state?
16. Why is durability important? Give a real-world scenario where it's critical.
17. Explain shadow paging technique. What are its advantages and disadvantages?
18. Draw precedence graph for: R1(A), W2(A), W1(B), R2(B), W1(A), W2(B). Is it serializable?
19. How does a checkpoint reduce recovery time?
20. Describe the three phases of ARIES recovery.

### Advanced Level

21. Prove that every conflict serializable schedule is also view serializable.
22. Design a recovery algorithm using WAL for a system with three concurrent transactions.
23. Compare WAL and shadow paging in terms of performance, concurrency, and recovery speed.
24. Given a schedule, convert it to an equivalent serial schedule if possible.
25. Explain how ARIES handles nested transactions and partial rollbacks.

## 9. Common Misconceptions

### ❌ Misconception 1: "COMMIT makes changes visible immediately"
**✅ Reality:** COMMIT makes changes durable. Visibility to other transactions depends on isolation level.

### ❌ Misconception 2: "Serializability means transactions execute one at a time"
**✅ Reality:** Serializable schedules can execute concurrently, but produce same result as serial execution.

### ❌ Misconception 3: "Two reads never conflict"
**✅ Reality:** Correct! Two reads on the same item don't conflict (both can proceed safely).

### ❌ Misconception 4: "Checkpoints guarantee no data loss"
**✅ Reality:** Checkpoints speed up recovery but don't prevent data loss. Committed transactions are durable regardless.

### ❌ Misconception 5: "View serializability is stricter than conflict"
**✅ Reality:** Opposite! View serializability is more relaxed (View ⊇ Conflict).

### ❌ Misconception 6: "ARIES only redoes committed transactions"
**✅ Reality:** ARIES redos ALL transactions (committed or not), then undoes uncommitted ones.

### ❌ Misconception 7: "Durability means data never lost"
**✅ Reality:** Durability guarantees committed transactions survive crashes, but not disk failures (need backups/replication).

## 10. Quick Revision Notes

### ACID Quick Reference

**A**tomicity: All or nothing
**C**onsistency: Valid state to valid state
**I**solation: No interference
**D**urability: Committed = permanent

### Conflict Serializability Steps

1. List all operations from all transactions
2. Identify conflicting operation pairs
3. Draw precedence graph (edges for conflicts)
4. If acyclic → serializable ✓
5. If cyclic → not serializable ✗

### WAL Recovery Steps

1. **Redo:** Reapply committed transactions
2. **Undo:** Rollback uncommitted transactions
3. Result: Consistent state

### ARIES Phases

1. **Analysis:** Determine active/committed transactions
2. **Redo:** Reapply all changes
3. **Undo:** Rollback uncommitted

### Transaction States

```
BEGIN → ACTIVE → PARTIALLY COMMITTED → COMMITTED
                      ↓
                   FAILED → ABORTED
```

## 11. Further Reading

1. **Advanced Concurrency Control:**
   - Timestamp ordering
   - Multiversion concurrency control (MVCC)
   - Optimistic concurrency control

2. **Distributed Transactions:**
   - Two-phase commit (2PC)
   - Three-phase commit (3PC)
   - Paxos, Raft consensus

3. **Advanced Recovery:**
   - Media recovery
   - Point-in-time recovery
   - Database replication

4. **Modern Approaches:**
   - In-memory databases (recovery strategies)
   - NoSQL transaction models
   - NewSQL systems

---

**End of Chapter 17**
