# Chapter 06: Transactions and Concurrency - MCQs

## Transaction Basics

1. **Transaction is:**
   - a) Single operation
   - b) Sequence of operations as single unit
   - c) Random operations
   - d) No operations
   - **Answer: b) Sequence of operations as single unit**

2. **ACID properties stand for:**
   - a) Random properties
   - b) Atomicity, Consistency, Isolation, Durability
   - c) No properties
   - d) Single property
   - **Answer: b) Atomicity, Consistency, Isolation, Durability**

3. **Atomicity means:**
   - a) Partial execution acceptable
   - b) All or nothing execution
   - c) Random execution
   - d) No execution
   - **Answer: b) All or nothing execution**

4. **Consistency means:**
   - a) Random state
   - b) Transaction preserves database consistency
   - c) Inconsistent state
   - d) No state
   - **Answer: b) Transaction preserves database consistency**

5. **Isolation means:**
   - a) Transactions interfere
   - b) Concurrent transactions don't interfere
   - c) Random interference
   - d) No isolation
   - **Answer: b) Concurrent transactions don't interfere**

6. **Durability means:**
   - a) Temporary changes
   - b) Committed changes persist
   - c) Random persistence
   - d) No persistence
   - **Answer: b) Committed changes persist**

7. **Transaction commit:**
   - a) Cancels transaction
   - b) Makes changes permanent
   - c) Random action
   - d) No action
   - **Answer: b) Makes changes permanent**

8. **Transaction abort:**
   - a) Commits changes
   - b) Undoes changes and rolls back
   - c) Random action
   - d) No action
   - **Answer: b) Undoes changes and rolls back**

## Concurrency Control

9. **Concurrency control ensures:**
   - a) Serial execution only
   - b) Correct concurrent execution
   - c) Random execution
   - d) No control
   - **Answer: b) Correct concurrent execution**

10. **Problems without concurrency control:**
    - a) No problems
    - b) Lost update, dirty read, unrepeatable read
    - c) Perfect execution
    - d) Random problems
    - **Answer: b) Lost update, dirty read, unrepeatable read**

11. **Lost update occurs when:**
    - a) No updates
    - b) Two transactions overwrite each other's updates
    - c) Random occurrence
    - d) All updates saved
    - **Answer: b) Two transactions overwrite each other's updates**

12. **Dirty read occurs when:**
    - a) Reading committed data
    - b) Reading uncommitted data
    - c) Random read
    - d) No read
    - **Answer: b) Reading uncommitted data**

13. **Unrepeatable read:**
    - a) Same value twice
    - b) Different values in same transaction
    - c) Random read
    - d) No read
    - **Answer: b) Different values in same transaction**

14. **Phantom read:**
    - a) No phantoms
    - b) Different rows returned in same query
    - c) Random read
    - d) Same rows
    - **Answer: b) Different rows returned in same query**

## Serializability

15. **Serial schedule:**
    - a) Concurrent execution
    - b) Transactions execute one after another
    - c) Random schedule
    - d) No schedule
    - **Answer: b) Transactions execute one after another**

16. **Serializable schedule:**
    - a) Random schedule
    - b) Equivalent to some serial schedule
    - c) Non-equivalent
    - d) No schedule
    - **Answer: b) Equivalent to some serial schedule**

17. **Conflict serializability:**
    - a) Random conflicts
    - b) Based on conflicting operations
    - c) No conflicts
    - d) All operations
    - **Answer: b) Based on conflicting operations**

18. **Conflicting operations:**
    - a) Different objects
    - b) Same object, at least one write
    - c) Random operations
    - d) No conflicts
    - **Answer: b) Same object, at least one write**

19. **View serializability:**
    - a) Random view
    - b) Based on view equivalence
    - c) No view
    - d) Only conflicts
    - **Answer: b) Based on view equivalence**

20. **Precedence graph:**
    - a) Random graph
    - b) Graph showing transaction dependencies
    - c) No graph
    - d) Only nodes
    - **Answer: b) Graph showing transaction dependencies**

21. **Conflict serializable if:**
    - a) Cycle exists
    - b) Precedence graph is acyclic
    - c) Random graph
    - d) No graph
    - **Answer: b) Precedence graph is acyclic**

## Locking Protocols

22. **Lock is:**
    - a) No mechanism
    - b) Mechanism to control access
    - c) Random mechanism
    - d) No control
    - **Answer: b) Mechanism to control access**

23. **Shared lock (S):**
    - a) Exclusive access
    - b) Read-only access, multiple allowed
    - c) No access
    - d) Random access
    - **Answer: b) Read-only access, multiple allowed**

24. **Exclusive lock (X):**
    - a) Multiple access
    - b) Read-write access, single holder
    - c) Random access
    - d) No access
    - **Answer: b) Read-write access, single holder**

25. **Lock compatibility:**
    - a) All compatible
    - b) S-S compatible, others not
    - c) None compatible
    - d) Random compatibility
    - **Answer: b) S-S compatible, others not**

26. **Two-phase locking (2PL):**
    - a) Single phase
    - b) Growing phase, then shrinking phase
    - c) Random phases
    - d) No phases
    - **Answer: b) Growing phase, then shrinking phase**

27. **Growing phase:**
    - a) Release locks
    - b) Acquire locks only
    - c) Random actions
    - d) No actions
    - **Answer: b) Acquire locks only**

28. **Shrinking phase:**
    - a) Acquire locks
    - b) Release locks only
    - c) Random actions
    - d) No actions
    - **Answer: b) Release locks only**

29. **2PL guarantees:**
    - a) Random execution
    - b) Conflict serializability
    - c) No guarantee
    - d) View serializability only
    - **Answer: b) Conflict serializability**

30. **Strict 2PL:**
    - a) Release anytime
    - b) Hold exclusive locks until commit
    - c) Random release
    - d) No holding
    - **Answer: b) Hold exclusive locks until commit**

31. **Rigorous 2PL:**
    - a) Release anytime
    - b) Hold all locks until commit
    - c) Random release
    - d) No holding
    - **Answer: b) Hold all locks until commit**

## Deadlock in Transactions

32. **Deadlock in transactions:**
    - a) No waiting
    - b) Circular wait for locks
    - c) Random wait
    - d) All progress
    - **Answer: b) Circular wait for locks**

33. **Wait-for graph for deadlock:**
    - a) No graph
    - b) Shows which transaction waits for which
    - c) Random graph
    - d) No waiting
    - **Answer: b) Shows which transaction waits for which**

34. **Deadlock detection:**
    - a) No detection
    - b) Check for cycles in wait-for graph
    - c) Random check
    - d) No cycles
    - **Answer: b) Check for cycles in wait-for graph**

35. **Wait-Die scheme:**
    - a) Younger waits
    - b) Older waits, younger dies (aborts)
    - c) Random scheme
    - d) No scheme
    - **Answer: b) Older waits, younger dies (aborts)**

36. **Wound-Wait scheme:**
    - a) Older waits
    - b) Older wounds (aborts) younger, younger waits
    - c) Random scheme
    - d) No scheme
    - **Answer: b) Older wounds (aborts) younger, younger waits**

37. **Timeout-based deadlock:**
    - a) Wait forever
    - b) Abort if waiting too long
    - c) Random timeout
    - d) No timeout
    - **Answer: b) Abort if waiting too long**

## Timestamp Ordering

38. **Timestamp ordering:**
    - a) Random ordering
    - b) Use timestamps to order transactions
    - c) No ordering
    - d) Only locks
    - **Answer: b) Use timestamps to order transactions**

39. **Each transaction has:**
    - a) No timestamp
    - b) Unique timestamp
    - c) Random timestamp
    - d) Multiple timestamps
    - **Answer: b) Unique timestamp**

40. **Read timestamp (RTS):**
    - a) Random time
    - b) Largest timestamp of read
    - c) Write time
    - d) No timestamp
    - **Answer: b) Largest timestamp of read**

41. **Write timestamp (WTS):**
    - a) Random time
    - b) Largest timestamp of write
    - c) Read time
    - d) No timestamp
    - **Answer: b) Largest timestamp of write**

42. **If TS(T) < WTS(x):**
    - a) Allow operation
    - b) Abort T (late read)
    - c) Random action
    - d) No action
    - **Answer: b) Abort T (late read)**

43. **If TS(T) < RTS(x):**
    - a) Allow write
    - b) Abort T (late write)
    - c) Random action
    - d) No action
    - **Answer: b) Abort T (late write)**

44. **Timestamp ordering guarantees:**
    - a) Random execution
    - b) Conflict serializability
    - c) No guarantee
    - d) Only view serializability
    - **Answer: b) Conflict serializability**

## Optimistic Concurrency Control

45. **Optimistic concurrency control:**
    - a) Locks always
    - b) Assume conflicts rare
    - c) Pessimistic
    - d) Random control
    - **Answer: b) Assume conflicts rare**

46. **OCC phases:**
    - a) Single phase
    - b) Read, Validation, Write
    - c) Random phases
    - d) No phases
    - **Answer: b) Read, Validation, Write**

47. **Read phase:**
    - a) Write data
    - b) Read and write to local copy
    - c) Random action
    - d) No action
    - **Answer: b) Read and write to local copy**

48. **Validation phase:**
    - a) No checking
    - b) Check for conflicts
    - c) Random check
    - d) Always valid
    - **Answer: b) Check for conflicts**

49. **Write phase:**
    - a) Read only
    - b) Apply changes to database
    - c) Random action
    - d) No action
    - **Answer: b) Apply changes to database**

50. **If validation fails:**
    - a) Commit
    - b) Abort transaction
    - c) Random action
    - d) Continue
    - **Answer: b) Abort transaction**

## Multiversion Concurrency Control

51. **Multiversion concurrency control (MVCC):**
    - a) Single version
    - b) Keep multiple versions of data
    - c) Random versions
    - d) No versions
    - **Answer: b) Keep multiple versions of data**

52. **MVCC allows:**
    - a) No concurrency
    - b) Readers don't block writers
    - c) Random blocking
    - d) All block
    - **Answer: b) Readers don't block writers**

53. **Each write creates:**
    - a) No version
    - b) New version
    - c) Random version
    - d) Deletes version
    - **Answer: b) New version**

54. **Transaction reads:**
    - a) Latest version always
    - b) Appropriate version based on timestamp
    - c) Random version
    - d) No version
    - **Answer: b) Appropriate version based on timestamp**

55. **Garbage collection in MVCC:**
    - a) Keep all versions
    - b) Remove old versions
    - c) Random removal
    - d) No removal
    - **Answer: b) Remove old versions**

## Distributed Transactions

56. **Distributed transaction:**
    - a) Single site
    - b) Accesses data at multiple sites
    - c) Random sites
    - d) No sites
    - **Answer: b) Accesses data at multiple sites**

57. **Distributed commit:**
    - a) Single site
    - b) All sites commit or all abort
    - c) Random commit
    - d) Independent commits
    - **Answer: b) All sites commit or all abort**

58. **Two-phase commit (2PC) coordinator:**
    - a) No role
    - b) Manages commit protocol
    - c) Random role
    - d) Participant only
    - **Answer: b) Manages commit protocol**

59. **2PC Phase 1 (Voting):**
    - a) Commits immediately
    - b) Coordinator asks participants to prepare
    - c) Random phase
    - d) No phase
    - **Answer: b) Coordinator asks participants to prepare**

60. **2PC Phase 2 (Decision):**
    - a) Random decision
    - b) Coordinator decides commit or abort
    - c) No decision
    - d) Participants decide
    - **Answer: b) Coordinator decides commit or abort**

61. **Participant votes NO:**
    - a) Commit anyway
    - b) Coordinator aborts transaction
    - c) Random action
    - d) No action
    - **Answer: b) Coordinator aborts transaction**

62. **All vote YES:**
    - a) Still abort
    - b) Coordinator commits
    - c) Random action
    - d) No action
    - **Answer: b) Coordinator commits**

63. **2PC blocking:**
    - a) Non-blocking
    - b) Participants block if coordinator fails
    - c) No blocking
    - d) Random blocking
    - **Answer: b) Participants block if coordinator fails**

64. **Three-phase commit (3PC):**
    - a) Two phases
    - b) Non-blocking variant
    - c) Random phases
    - d) More blocking
    - **Answer: b) Non-blocking variant**

65. **3PC extra phase:**
    - a) No extra
    - b) Pre-commit phase
    - c) Random phase
    - d) Post-commit
    - **Answer: b) Pre-commit phase**

## Distributed Deadlock

66. **Distributed deadlock:**
    - a) Single site
    - b) Deadlock across multiple sites
    - c) Random deadlock
    - d) No deadlock
    - **Answer: b) Deadlock across multiple sites**

67. **Global wait-for graph:**
    - a) Local only
    - b) Combined wait-for graphs from all sites
    - c) Random graph
    - d) No graph
    - **Answer: b) Combined wait-for graphs from all sites**

68. **Centralized deadlock detection:**
    - a) No center
    - b) Single site builds global graph
    - c) Random detection
    - d) No detection
    - **Answer: b) Single site builds global graph**

69. **Distributed deadlock detection:**
    - a) Single site
    - b) Each site does local detection
    - c) Random detection
    - d) No detection
    - **Answer: b) Each site does local detection**

70. **Phantom deadlock:**
    - a) Real deadlock
    - b) False deadlock due to message delays
    - c) Random deadlock
    - d) No deadlock
    - **Answer: b) False deadlock due to message delays**

## Replication in Transactions

71. **Replicated data:**
    - a) Single copy
    - b) Multiple copies at different sites
    - c) Random copies
    - d) No copies
    - **Answer: b) Multiple copies at different sites**

72. **Read-one-write-all:**
    - a) Write one
    - b) Read any copy, write all copies
    - c) Random protocol
    - d) No protocol
    - **Answer: b) Read any copy, write all copies**

73. **ROWA problem:**
    - a) Very available
    - b) Low availability (any site failure)
    - c) Random problem
    - d) No problem
    - **Answer: b) Low availability (any site failure)**

74. **Read-one-write-all-available:**
    - a) Write unavailable
    - b) Write only available copies
    - c) Random write
    - d) No write
    - **Answer: b) Write only available copies**

75. **Quorum consensus:**
    - a) Single copy
    - b) Read and write quorums
    - c) Random quorum
    - d) No quorum
    - **Answer: b) Read and write quorums**

76. **Read quorum (Nr) + Write quorum (Nw):**
    - a) Random sum
    - b) Must be > N (total replicas)
    - c) No constraint
    - d) Any value
    - **Answer: b) Must be > N (total replicas)**

77. **Two write quorums:**
    - a) May not intersect
    - b) Must intersect
    - c) Random intersection
    - d) No intersection
    - **Answer: b) Must intersect**

## Isolation Levels

78. **Read uncommitted:**
    - a) Strict isolation
    - b) Allows dirty reads
    - c) Random level
    - d) Full isolation
    - **Answer: b) Allows dirty reads**

79. **Read committed:**
    - a) Dirty reads allowed
    - b) No dirty reads
    - c) Random level
    - d) Strictest level
    - **Answer: b) No dirty reads**

80. **Repeatable read:**
    - a) Values can change
    - b) Same values within transaction
    - c) Random reads
    - d) No repeatability
    - **Answer: b) Same values within transaction**

81. **Serializable:**
    - a) Weakest level
    - b) Strictest isolation level
    - c) Random level
    - d) No isolation
    - **Answer: b) Strictest isolation level**

82. **Snapshot isolation:**
    - a) No snapshots
    - b) Transaction sees consistent snapshot
    - c) Random snapshot
    - d) Always current
    - **Answer: b) Transaction sees consistent snapshot**

## Transaction Recovery

83. **Write-ahead logging (WAL):**
    - a) Write after commit
    - b) Log changes before writing to database
    - c) Random logging
    - d) No logging
    - **Answer: b) Log changes before writing to database**

84. **Undo logging:**
    - a) Redo only
    - b) Log old values for rollback
    - c) Random logging
    - d) No logging
    - **Answer: b) Log old values for rollback**

85. **Redo logging:**
    - a) Undo only
    - b) Log new values for recovery
    - c) Random logging
    - d) No logging
    - **Answer: b) Log new values for recovery**

86. **Undo/Redo logging:**
    - a) Single value
    - b) Log both old and new values
    - c) Random logging
    - d) No logging
    - **Answer: b) Log both old and new values**

87. **Checkpoint:**
    - a) No checkpoint
    - b) Point where all changes flushed to disk
    - c) Random point
    - d) No flushing
    - **Answer: b) Point where all changes flushed to disk**

88. **Recovery using logs:**
    - a) No recovery
    - b) Undo uncommitted, redo committed
    - c) Random recovery
    - d) No actions
    - **Answer: b) Undo uncommitted, redo committed**

## NoSQL and Eventual Consistency

89. **BASE model:**
    - a) ACID variant
    - b) Basically Available, Soft state, Eventual consistency
    - c) Random model
    - d) No model
    - **Answer: b) Basically Available, Soft state, Eventual consistency**

90. **Eventual consistency:**
    - a) Immediate consistency
    - b) All replicas eventually consistent
    - c) Never consistent
    - d) Random consistency
    - **Answer: b) All replicas eventually consistent**
