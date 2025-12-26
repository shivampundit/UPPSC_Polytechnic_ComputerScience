# Chapter 05: Failure Recovery - MCQs

## Failure Models

1. **Crash failure:**
   - a) Continues with errors
   - b) Process stops and doesn't resume
   - c) Random behavior
   - d) No failure
   - **Answer: b) Process stops and doesn't resume**

2. **Omission failure:**
   - a) Wrong output
   - b) Fails to send/receive messages
   - c) Random failure
   - d) No failure
   - **Answer: b) Fails to send/receive messages**

3. **Timing failure:**
   - a) Correct timing
   - b) Response outside time interval
   - c) Random timing
   - d) No failure
   - **Answer: b) Response outside time interval**

4. **Response failure:**
   - a) Correct response
   - b) Incorrect response value
   - c) Random response
   - d) No response
   - **Answer: b) Incorrect response value**

5. **Arbitrary/Byzantine failure:**
   - a) Predictable failure
   - b) Arbitrary behavior, malicious
   - c) Clean crash
   - d) No failure
   - **Answer: b) Arbitrary behavior, malicious**

6. **Fail-stop failure:**
   - a) Silent failure
   - b) Crash with detection
   - c) Random failure
   - d) No failure
   - **Answer: b) Crash with detection**

7. **Fail-silent failure:**
   - a) Noisy failure
   - b) Stops without notification
   - c) Random failure
   - d) No failure
   - **Answer: b) Stops without notification**

## Fault Tolerance Basics

8. **Fault tolerance:**
   - a) No faults
   - b) System continues despite faults
   - c) System fails
   - d) Random behavior
   - **Answer: b) System continues despite faults**

9. **Fault vs Error vs Failure:**
   - a) All same
   - b) Fault causes error causes failure
   - c) Random relation
   - d) No relation
   - **Answer: b) Fault causes error causes failure**

10. **Fault:**
    - a) System failure
    - b) Defect in component
    - c) Error state
    - d) Random issue
    - **Answer: b) Defect in component**

11. **Error:**
    - a) Failure
    - b) Incorrect internal state
    - c) Random state
    - d) Fault
    - **Answer: b) Incorrect internal state**

12. **Failure:**
    - a) Fault
    - b) System deviates from specification
    - c) Random deviation
    - d) Error only
    - **Answer: b) System deviates from specification**

13. **Fault prevention:**
    - a) Allows faults
    - b) Prevent occurrence of faults
    - c) Random prevention
    - d) No prevention
    - **Answer: b) Prevent occurrence of faults**

14. **Fault removal:**
    - a) Keep faults
    - b) Detect and eliminate faults
    - c) Random removal
    - d) No removal
    - **Answer: b) Detect and eliminate faults**

15. **Fault forecasting:**
    - a) No prediction
    - b) Estimate presence and consequences
    - c) Random forecast
    - d) No estimation
    - **Answer: b) Estimate presence and consequences**

## Redundancy

16. **Redundancy types:**
    - a) Single type
    - b) Information, time, physical
    - c) Random types
    - d) No redundancy
    - **Answer: b) Information, time, physical**

17. **Information redundancy:**
    - a) No extra data
    - b) Extra bits for error detection/correction
    - c) Random data
    - d) Single bit
    - **Answer: b) Extra bits for error detection/correction**

18. **Time redundancy:**
    - a) Single execution
    - b) Repeat operations
    - c) Random timing
    - d) No repetition
    - **Answer: b) Repeat operations**

19. **Physical redundancy:**
    - a) Single component
    - b) Extra hardware/software components
    - c) Random components
    - d) No extras
    - **Answer: b) Extra hardware/software components**

20. **Triple Modular Redundancy (TMR):**
    - a) Single module
    - b) Three modules, majority voting
    - c) Random modules
    - d) Two modules
    - **Answer: b) Three modules, majority voting**

21. **TMR can tolerate:**
    - a) No failures
    - b) One component failure
    - c) Two failures
    - d) All failures
    - **Answer: b) One component failure**

22. **N-version programming:**
    - a) Single version
    - b) Multiple independent implementations
    - c) Random programming
    - d) No versions
    - **Answer: b) Multiple independent implementations**

## Checkpointing

23. **Checkpointing:**
    - a) No saving
    - b) Saving process state periodically
    - c) Random saving
    - d) No state
    - **Answer: b) Saving process state periodically**

24. **Checkpoint contains:**
    - a) Nothing
    - b) Process state, memory, registers
    - c) Random data
    - d) Only code
    - **Answer: b) Process state, memory, registers**

25. **Independent checkpointing:**
    - a) Coordinated
    - b) Each process checkpoints independently
    - c) Random checkpoints
    - d) No checkpoints
    - **Answer: b) Each process checkpoints independently**

26. **Coordinated checkpointing:**
    - a) Independent
    - b) Processes coordinate checkpoint times
    - c) Random coordination
    - d) No coordination
    - **Answer: b) Processes coordinate checkpoint times**

27. **Advantage of coordinated checkpointing:**
    - a) Complex
    - b) Consistent global state, no domino effect
    - c) Random advantage
    - d) No advantage
    - **Answer: b) Consistent global state, no domino effect**

28. **Domino effect:**
    - a) No cascading
    - b) Cascading rollbacks to initial state
    - c) Random effect
    - d) No rollback
    - **Answer: b) Cascading rollbacks to initial state**

29. **Communication-induced checkpointing:**
    - a) No communication
    - b) Checkpoint triggered by messages
    - c) Random checkpoints
    - d) No triggers
    - **Answer: b) Checkpoint triggered by messages**

30. **Checkpoint overhead:**
    - a) No overhead
    - b) Time and storage for checkpoints
    - c) Random overhead
    - d) Negative overhead
    - **Answer: b) Time and storage for checkpoints**

## Recovery Techniques

31. **Backward recovery:**
    - a) Forward only
    - b) Rollback to previous state
    - c) Random recovery
    - d) No recovery
    - **Answer: b) Rollback to previous state**

32. **Forward recovery:**
    - a) Rollback
    - b) Continue from error state
    - c) Random recovery
    - d) No recovery
    - **Answer: b) Continue from error state**

33. **Backward recovery requires:**
    - a) Nothing
    - b) Checkpoints
    - c) Random data
    - d) No data
    - **Answer: b) Checkpoints**

34. **Forward recovery requires:**
    - a) Checkpoints only
    - b) Knowledge of error and correction
    - c) Random knowledge
    - d) No knowledge
    - **Answer: b) Knowledge of error and correction**

35. **Recovery line:**
    - a) Random line
    - b) Set of checkpoints for consistent state
    - c) Single checkpoint
    - d) No line
    - **Answer: b) Set of checkpoints for consistent state**

36. **Orphan message:**
    - a) Normal message
    - b) Message to rolled-back state
    - c) Random message
    - d) No message
    - **Answer: b) Message to rolled-back state**

37. **Lost message:**
    - a) Received message
    - b) Message lost in rollback
    - c) Random loss
    - d) No loss
    - **Answer: b) Message lost in rollback**

## Message Logging

38. **Message logging:**
    - a) No logging
    - b) Recording messages for replay
    - c) Random logging
    - d) No recording
    - **Answer: b) Recording messages for replay**

39. **Pessimistic logging:**
    - a) No synchronization
    - b) Log before processing
    - c) Random logging
    - d) No logging
    - **Answer: b) Log before processing**

40. **Optimistic logging:**
    - a) Log before
    - b) Log asynchronously
    - c) Random logging
    - d) No logging
    - **Answer: b) Log asynchronously**

41. **Causal logging:**
    - a) Random logging
    - b) Log only causally dependent messages
    - c) All messages
    - d) No logging
    - **Answer: b) Log only causally dependent messages**

42. **Piecewise deterministic assumption:**
    - a) Random execution
    - b) Execution determined by initial state and messages
    - c) No determinism
    - d) Unpredictable
    - **Answer: b) Execution determined by initial state and messages**

43. **Stable storage:**
    - a) Volatile memory
    - b) Non-volatile, reliable storage
    - c) Random storage
    - d) No storage
    - **Answer: b) Non-volatile, reliable storage**

## Replication for Fault Tolerance

44. **Active replication:**
    - a) Single active
    - b) All replicas process all requests
    - c) Random processing
    - d) No processing
    - **Answer: b) All replicas process all requests**

45. **Active replication requires:**
    - a) Random order
    - b) Deterministic processing, total order
    - c) No order
    - d) Partial order
    - **Answer: b) Deterministic processing, total order**

46. **Passive replication:**
    - a) All active
    - b) Primary processes, backups updated
    - c) Random processing
    - d) No processing
    - **Answer: b) Primary processes, backups updated**

47. **Passive replication primary fails:**
    - a) System fails
    - b) Backup becomes new primary
    - c) Random action
    - d) No action
    - **Answer: b) Backup becomes new primary**

48. **Semi-active replication:**
    - a) Fully active
    - b) Hybrid of active and passive
    - c) Random replication
    - d) No replication
    - **Answer: b) Hybrid of active and passive**

49. **State machine replication:**
    - a) Random states
    - b) Replicas as deterministic state machines
    - c) Non-deterministic
    - d) No states
    - **Answer: b) Replicas as deterministic state machines**

## Consensus in Presence of Failures

50. **Synchronous system consensus:**
    - a) Impossible
    - b) Solvable with crash failures
    - c) Random solution
    - d) No consensus
    - **Answer: b) Solvable with crash failures**

51. **Asynchronous system consensus:**
    - a) Always solvable
    - b) Impossible with even one crash (FLP)
    - c) Random result
    - d) Easy solution
    - **Answer: b) Impossible with even one crash (FLP)**

52. **Partial synchrony:**
    - a) Fully synchronous
    - b) Between synchronous and asynchronous
    - c) Random timing
    - d) No timing
    - **Answer: b) Between synchronous and asynchronous**

53. **Randomized consensus:**
    - a) Deterministic
    - b) Uses randomization to solve consensus
    - c) No randomization
    - d) Always fails
    - **Answer: b) Uses randomization to solve consensus**

54. **Failure detector:**
    - a) No detection
    - b) Oracle that provides failure information
    - c) Random detection
    - d) Perfect always
    - **Answer: b) Oracle that provides failure information**

55. **Perfect failure detector:**
    - a) Always wrong
    - b) No mistakes, eventually detects all
    - c) Random detection
    - d) Never detects
    - **Answer: b) No mistakes, eventually detects all**

56. **Eventually perfect failure detector:**
    - a) Always wrong
    - b) Eventually no mistakes
    - c) Random behavior
    - d) Never correct
    - **Answer: b) Eventually no mistakes**

## Recovery Protocols

57. **Two-phase commit (2PC) recovery:**
    - a) No recovery
    - b) Use logs to recover from failures
    - c) Random recovery
    - d) No logs
    - **Answer: b) Use logs to recover from failures**

58. **2PC coordinator failure:**
    - a) System continues
    - b) Participants block
    - c) Random behavior
    - d) No effect
    - **Answer: b) Participants block**

59. **2PC timeout mechanism:**
    - a) No timeouts
    - b) Detect failures and take action
    - c) Random timeouts
    - d) Infinite wait
    - **Answer: b) Detect failures and take action**

60. **Three-phase commit (3PC):**
    - a) Blocking
    - b) Non-blocking variant of 2PC
    - c) Random protocol
    - d) No commit
    - **Answer: b) Non-blocking variant of 2PC**

61. **Paxos commit:**
    - a) 2PC variant
    - b) Non-blocking atomic commit using Paxos
    - c) Random commit
    - d) No protocol
    - **Answer: b) Non-blocking atomic commit using Paxos**

## Crash Recovery

62. **Process crash recovery:**
    - a) No recovery
    - b) Restart from checkpoint
    - c) Random restart
    - d) No restart
    - **Answer: b) Restart from checkpoint**

63. **Warm restart:**
    - a) Cold start
    - b) Restart from recent checkpoint
    - c) Random restart
    - d) No restart
    - **Answer: b) Restart from recent checkpoint**

64. **Cold restart:**
    - a) Warm restart
    - b) Restart from initial state
    - c) Random restart
    - d) No restart
    - **Answer: b) Restart from initial state**

65. **Recovery manager:**
    - a) No management
    - b) Coordinates recovery process
    - c) Random coordination
    - d) No coordination
    - **Answer: b) Coordinates recovery process**

66. **Restart from checkpoint requires:**
    - a) Nothing
    - b) Valid checkpoint and logs
    - c) Random data
    - d) No data
    - **Answer: b) Valid checkpoint and logs**

## Byzantine Fault Tolerance

67. **BFT quorum:**
    - a) Simple majority
    - b) 2f+1 out of 3f+1 nodes
    - c) Random quorum
    - d) Single node
    - **Answer: b) 2f+1 out of 3f+1 nodes**

68. **BFT view change:**
    - a) No change
    - b) Replace suspected faulty primary
    - c) Random change
    - d) Never changes
    - **Answer: b) Replace suspected faulty primary**

69. **Authentication in BFT:**
    - a) No authentication
    - b) Digital signatures, MACs
    - c) Random auth
    - d) Weak security
    - **Answer: b) Digital signatures, MACs**

70. **PBFT garbage collection:**
    - a) No cleanup
    - b) Remove old state and messages
    - c) Random deletion
    - d) Keep everything
    - **Answer: b) Remove old state and messages**

## Failure Detection

71. **Heartbeat mechanism:**
    - a) No communication
    - b) Periodic "I'm alive" messages
    - c) Random messages
    - d) No messages
    - **Answer: b) Periodic "I'm alive" messages**

72. **Timeout-based detection:**
    - a) Immediate detection
    - b) Declare failure if no response in time
    - c) Random detection
    - d) No detection
    - **Answer: b) Declare failure if no response in time**

73. **Ping-echo:**
    - a) No communication
    - b) Send ping, expect echo
    - c) Random communication
    - d) No response
    - **Answer: b) Send ping, expect echo**

74. **False positive in failure detection:**
    - a) Correct detection
    - b) Declare alive process as failed
    - c) Random detection
    - d) No error
    - **Answer: b) Declare alive process as failed**

75. **False negative in failure detection:**
    - a) Correct detection
    - b) Fail to detect actual failure
    - c) Random detection
    - d) No error
    - **Answer: b) Fail to detect actual failure**

76. **Completeness property:**
    - a) No detection
    - b) Eventually detect all failures
    - c) Random detection
    - d) Never detect
    - **Answer: b) Eventually detect all failures**

77. **Accuracy property:**
    - a) Many false positives
    - b) No false positives
    - c) Random accuracy
    - d) Always wrong
    - **Answer: b) No false positives**

## Recovery-Oriented Computing

78. **MTBF (Mean Time Between Failures):**
    - a) Random time
    - b) Average time system runs without failure
    - c) Fixed time
    - d) No meaning
    - **Answer: b) Average time system runs without failure**

79. **MTTR (Mean Time To Repair):**
    - a) Random time
    - b) Average time to recover from failure
    - c) Fixed time
    - d) No meaning
    - **Answer: b) Average time to recover from failure**

80. **Availability:**
    - a) Random metric
    - b) MTBF / (MTBF + MTTR)
    - c) No formula
    - d) Only MTBF
    - **Answer: b) MTBF / (MTBF + MTTR)**

81. **High availability (HA):**
    - a) Low availability
    - b) System available very high percentage of time
    - c) Random availability
    - d) No availability
    - **Answer: b) System available very high percentage of time**

82. **Recovery-oriented computing focuses on:**
    - a) Prevention only
    - b) Fast recovery over prevention
    - c) Random focus
    - d) No focus
    - **Answer: b) Fast recovery over prevention**

## Self-Healing Systems

83. **Self-healing:**
    - a) Manual intervention
    - b) Automatic detection and recovery
    - c) Random healing
    - d) No healing
    - **Answer: b) Automatic detection and recovery**

84. **Autonomic computing:**
    - a) Manual control
    - b) Self-configuring, self-healing, self-optimizing
    - c) Random computing
    - d) No automation
    - **Answer: b) Self-configuring, self-healing, self-optimizing**

85. **Rejuvenation:**
    - a) Wait for failure
    - b) Proactive restart to clear errors
    - c) Random restart
    - d) No action
    - **Answer: b) Proactive restart to clear errors**

86. **Software aging:**
    - a) Improvement over time
    - b) Performance degradation over time
    - c) Random behavior
    - d) No change
    - **Answer: b) Performance degradation over time**

## Dependability

87. **Dependability attributes:**
    - a) Single attribute
    - b) Availability, reliability, safety, maintainability
    - c) Random attributes
    - d) No attributes
    - **Answer: b) Availability, reliability, safety, maintainability**

88. **Reliability:**
    - a) Random metric
    - b) Probability of correct operation
    - c) No metric
    - d) Always 100%
    - **Answer: b) Probability of correct operation**

89. **Safety:**
    - a) No concern
    - b) No catastrophic consequences
    - c) Random safety
    - d) Ignore failures
    - **Answer: b) No catastrophic consequences**

90. **Graceful degradation:**
    - a) Complete failure
    - b) Reduced functionality instead of failure
    - c) Random degradation
    - d) No degradation
    - **Answer: b) Reduced functionality instead of failure**
