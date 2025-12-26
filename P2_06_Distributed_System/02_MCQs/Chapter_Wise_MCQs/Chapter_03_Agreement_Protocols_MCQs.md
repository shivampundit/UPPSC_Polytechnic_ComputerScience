# Chapter 03: Agreement Protocols - MCQs

## Consensus Problem

1. **Consensus problem requires:**
   - a) Random decisions
   - b) All correct processes agree on same value
   - c) No agreement
   - d) Different values
   - **Answer: b) All correct processes agree on same value**

2. **Consensus properties include:**
   - a) Single property
   - b) Agreement, validity, termination
   - c) Random properties
   - d) No properties
   - **Answer: b) Agreement, validity, termination**

3. **Agreement property means:**
   - a) Different decisions
   - b) All correct processes decide on same value
   - c) Random decisions
   - d) No decision
   - **Answer: b) All correct processes decide on same value**

4. **Validity property means:**
   - a) Random value
   - b) Decided value was proposed by some process
   - c) Any value
   - d) No validity
   - **Answer: b) Decided value was proposed by some process**

5. **Termination property means:**
   - a) Never terminates
   - b) All correct processes eventually decide
   - c) Random termination
   - d) No termination
   - **Answer: b) All correct processes eventually decide**

6. **Consensus is impossible in:**
   - a) Synchronous systems
   - b) Asynchronous systems with one failure (FLP impossibility)
   - c) All systems
   - d) No systems
   - **Answer: b) Asynchronous systems with one failure (FLP impossibility)**

7. **FLP impossibility result:**
   - a) Consensus always possible
   - b) No deterministic consensus in async system with crash
   - c) Easy consensus
   - d) Random result
   - **Answer: b) No deterministic consensus in async system with crash**

## Byzantine Failures

8. **Byzantine failure:**
   - a) Simple crash
   - b) Arbitrary/malicious behavior
   - c) Clean stop
   - d) No failure
   - **Answer: b) Arbitrary/malicious behavior**

9. **Byzantine failures include:**
   - a) Only crashes
   - b) Incorrect messages, delay, malicious acts
   - c) Clean stops
   - d) No behaviors
   - **Answer: b) Incorrect messages, delay, malicious acts**

10. **Byzantine fault tolerance (BFT):**
    - a) No tolerance
    - b) System operates despite Byzantine failures
    - c) Fails immediately
    - d) Random behavior
    - **Answer: b) System operates despite Byzantine failures**

11. **Byzantine Generals Problem:**
    - a) Simple problem
    - b) Reaching agreement with traitors
    - c) No problem
    - d) Random scenario
    - **Answer: b) Reaching agreement with traitors**

12. **Byzantine agreement requires:**
    - a) Any number of nodes
    - b) At least 3f+1 nodes to tolerate f failures
    - c) Single node
    - d) Random number
    - **Answer: b) At least 3f+1 nodes to tolerate f failures**

13. **For f Byzantine failures, minimum processes needed:**
    - a) f+1
    - b) 3f+1
    - c) 2f+1
    - d) f
    - **Answer: b) 3f+1**

## Byzantine Agreement Algorithms

14. **Lamport-Shostak-Pease (LSP) algorithm:**
    - a) Random algorithm
    - b) Byzantine agreement for synchronous systems
    - c) Asynchronous only
    - d) No algorithm
    - **Answer: b) Byzantine agreement for synchronous systems**

15. **LSP Oral Messages algorithm (OM):**
    - a) Written messages
    - b) Unsigned messages, recursive
    - c) Random messages
    - d) No messages
    - **Answer: b) Unsigned messages, recursive**

16. **OM(m) tolerates:**
    - a) Random failures
    - b) Up to m Byzantine failures
    - c) No failures
    - d) Infinite failures
    - **Answer: b) Up to m Byzantine failures**

17. **LSP Signed Messages algorithm (SM):**
    - a) Unsigned only
    - b) Digitally signed messages
    - c) Random signatures
    - d) No signatures
    - **Answer: b) Digitally signed messages**

18. **SM advantage over OM:**
    - a) More complex
    - b) Fewer rounds, fewer messages
    - c) Random advantage
    - d) No advantage
    - **Answer: b) Fewer rounds, fewer messages**

19. **SM(m) requires:**
    - a) 3f+1 nodes
    - b) f+1 nodes for f failures
    - c) Random nodes
    - d) Single node
    - **Answer: b) f+1 nodes for f failures**

## Practical Byzantine Fault Tolerance

20. **PBFT (Practical BFT):**
    - a) Impractical algorithm
    - b) Efficient BFT for asynchronous systems
    - c) Synchronous only
    - d) Random algorithm
    - **Answer: b) Efficient BFT for asynchronous systems**

21. **PBFT phases:**
    - a) Single phase
    - b) Pre-prepare, Prepare, Commit
    - c) Random phases
    - d) No phases
    - **Answer: b) Pre-prepare, Prepare, Commit**

22. **PBFT primary:**
    - a) No leader
    - b) Coordinates requests
    - c) Random node
    - d) All nodes equal
    - **Answer: b) Coordinates requests**

23. **PBFT view change:**
    - a) No change
    - b) Replaces faulty primary
    - c) Random change
    - d) Never changes
    - **Answer: b) Replaces faulty primary**

24. **PBFT tolerates:**
    - a) All failures
    - b) Up to f failures with 3f+1 replicas
    - c) No failures
    - d) Random number
    - **Answer: b) Up to f failures with 3f+1 replicas**

25. **PBFT message complexity:**
    - a) Exponential
    - b) O(n²) per request
    - c) Constant
    - d) Random
    - **Answer: b) O(n²) per request**

## Paxos Algorithm

26. **Paxos solves:**
    - a) Random problem
    - b) Consensus in asynchronous system
    - c) Byzantine failures
    - d) No problem
    - **Answer: b) Consensus in asynchronous system**

27. **Paxos assumes:**
    - a) Byzantine failures
    - b) Crash failures, asynchronous network
    - c) Synchronous system
    - d) No failures
    - **Answer: b) Crash failures, asynchronous network**

28. **Paxos roles:**
    - a) Single role
    - b) Proposer, Acceptor, Learner
    - c) Random roles
    - d) No roles
    - **Answer: b) Proposer, Acceptor, Learner**

29. **Proposer in Paxos:**
    - a) Accepts values
    - b) Proposes values
    - c) Learns values
    - d) Random role
    - **Answer: b) Proposes values**

30. **Acceptor in Paxos:**
    - a) Proposes values
    - b) Accepts/rejects proposals
    - c) Random role
    - d) No role
    - **Answer: b) Accepts/rejects proposals**

31. **Learner in Paxos:**
    - a) Proposes values
    - b) Learns chosen value
    - c) Random role
    - d) No role
    - **Answer: b) Learns chosen value**

32. **Paxos phases:**
    - a) Single phase
    - b) Prepare and Accept
    - c) Random phases
    - d) No phases
    - **Answer: b) Prepare and Accept**

33. **Prepare phase (Phase 1):**
    - a) Accepts value
    - b) Proposer sends prepare with number
    - c) Random phase
    - d) No phase
    - **Answer: b) Proposer sends prepare with number**

34. **Accept phase (Phase 2):**
    - a) Prepare only
    - b) Proposer sends accept request
    - c) Random phase
    - d) No phase
    - **Answer: b) Proposer sends accept request**

35. **Paxos quorum:**
    - a) Single acceptor
    - b) Majority of acceptors
    - c) All acceptors
    - d) Random number
    - **Answer: b) Majority of acceptors**

36. **Multi-Paxos:**
    - a) Single decision
    - b) Sequence of Paxos instances
    - c) Random decisions
    - d) No sequence
    - **Answer: b) Sequence of Paxos instances**

37. **Multi-Paxos optimization:**
    - a) More messages
    - b) Stable leader reduces messages
    - c) Random optimization
    - d) No optimization
    - **Answer: b) Stable leader reduces messages**

## Raft Consensus Algorithm

38. **Raft designed for:**
    - a) Complexity
    - b) Understandability and practicality
    - c) Random design
    - d) No purpose
    - **Answer: b) Understandability and practicality**

39. **Raft roles:**
    - a) Single role
    - b) Leader, Follower, Candidate
    - c) Random roles
    - d) No roles
    - **Answer: b) Leader, Follower, Candidate**

40. **Raft leader:**
    - a) No leader
    - b) Handles all client requests
    - c) Random node
    - d) All nodes equal
    - **Answer: b) Handles all client requests**

41. **Raft follower:**
    - a) Proposes values
    - b) Responds to leader/candidate
    - c) Leads system
    - d) Random role
    - **Answer: b) Responds to leader/candidate**

42. **Raft candidate:**
    - a) Normal state
    - b) Competing to become leader
    - c) Random state
    - d) Permanent state
    - **Answer: b) Competing to become leader**

43. **Raft term:**
    - a) Random period
    - b) Logical time period
    - c) No timing
    - d) Physical time
    - **Answer: b) Logical time period**

44. **Raft leader election:**
    - a) Random selection
    - b) Candidate gets majority votes
    - c) Fixed leader
    - d) No election
    - **Answer: b) Candidate gets majority votes**

45. **Raft log replication:**
    - a) No replication
    - b) Leader replicates log to followers
    - c) Random replication
    - d) Each node independent
    - **Answer: b) Leader replicates log to followers**

46. **Raft commit:**
    - a) Single replica
    - b) Majority have replicated entry
    - c) Random commit
    - d) No commit
    - **Answer: b) Majority have replicated entry**

47. **Raft safety:**
    - a) No guarantees
    - b) Election safety, leader append-only, log matching
    - c) Random safety
    - d) Weak guarantees
    - **Answer: b) Election safety, leader append-only, log matching**

## Two Generals Problem

48. **Two Generals Problem:**
    - a) Easy problem
    - b) Impossible to guarantee agreement over unreliable channel
    - c) Always solvable
    - d) Random problem
    - **Answer: b) Impossible to guarantee agreement over unreliable channel**

49. **Two Generals Problem shows:**
    - a) Easy communication
    - b) Limits of distributed agreement
    - c) Perfect communication
    - d) No limits
    - **Answer: b) Limits of distributed agreement**

50. **In Two Generals, acknowledgment:**
    - a) Guarantees success
    - b) Itself needs acknowledgment
    - c) Perfect solution
    - d) No need
    - **Answer: b) Itself needs acknowledgment**

## Atomic Broadcast

51. **Atomic broadcast ensures:**
    - a) Random delivery
    - b) All processes receive all messages in same order
    - c) Different orders
    - d) No delivery
    - **Answer: b) All processes receive all messages in same order**

52. **Atomic broadcast properties:**
    - a) Single property
    - b) Validity, agreement, integrity, total order
    - c) Random properties
    - d) No properties
    - **Answer: b) Validity, agreement, integrity, total order**

53. **Total order property:**
    - a) Random order
    - b) All processes deliver in same order
    - c) Different orders
    - d) No order
    - **Answer: b) All processes deliver in same order**

54. **Atomic broadcast is equivalent to:**
    - a) Random problem
    - b) Consensus
    - c) Simple broadcast
    - d) No equivalence
    - **Answer: b) Consensus**

## Group Communication

55. **Group communication:**
    - a) One-to-one
    - b) Message sent to group of processes
    - c) Random communication
    - d) No groups
    - **Answer: b) Message sent to group of processes**

56. **Multicast:**
    - a) Single recipient
    - b) One-to-many communication
    - c) Random cast
    - d) No communication
    - **Answer: b) One-to-many communication**

57. **Reliable multicast:**
    - a) May lose messages
    - b) All correct processes receive message
    - c) Random delivery
    - d) No reliability
    - **Answer: b) All correct processes receive message**

58. **Ordered multicast:**
    - a) Random order
    - b) Messages delivered in specific order
    - c) No order
    - d) Any order
    - **Answer: b) Messages delivered in specific order**

59. **FIFO ordering:**
    - a) Random order
    - b) Messages from same sender in send order
    - c) No order
    - d) Reverse order
    - **Answer: b) Messages from same sender in send order**

60. **Causal ordering:**
    - a) No causality
    - b) Causally related messages in order
    - c) Random order
    - d) No order
    - **Answer: b) Causally related messages in order**

61. **Total ordering:**
    - a) Random order
    - b) All processes see same message order
    - c) Different orders
    - d) No order
    - **Answer: b) All processes see same message order**

## Vector Clocks

62. **Vector clocks track:**
    - a) Physical time
    - b) Causal relationships between events
    - c) Random events
    - d) No tracking
    - **Answer: b) Causal relationships between events**

63. **Vector clock size:**
    - a) Single element
    - b) One entry per process
    - c) Random size
    - d) No size
    - **Answer: b) One entry per process**

64. **Vector clock update on event:**
    - a) No update
    - b) Increment own counter
    - c) Random update
    - d) Decrement
    - **Answer: b) Increment own counter**

65. **Vector clock on send:**
    - a) No action
    - b) Include vector with message
    - c) Random action
    - d) Reset vector
    - **Answer: b) Include vector with message**

66. **Vector clock on receive:**
    - a) Ignore received
    - b) Take element-wise maximum, then increment own
    - c) Random update
    - d) No update
    - **Answer: b) Take element-wise maximum, then increment own**

67. **Comparing vector clocks:**
    - a) Single comparison
    - b) Element-wise comparison for causality
    - c) Random comparison
    - d) No comparison
    - **Answer: b) Element-wise comparison for causality**

68. **Concurrent events have:**
    - a) Causal relation
    - b) Incomparable vectors
    - c) Random vectors
    - d) Identical vectors
    - **Answer: b) Incomparable vectors**

## Distributed Snapshots

69. **Distributed snapshot captures:**
    - a) Single state
    - b) Consistent global state
    - c) Random state
    - d) No state
    - **Answer: b) Consistent global state**

70. **Chandy-Lamport algorithm:**
    - a) Random algorithm
    - b) Distributed snapshot algorithm
    - c) No algorithm
    - d) Centralized
    - **Answer: b) Distributed snapshot algorithm**

71. **Chandy-Lamport uses:**
    - a) Random messages
    - b) Marker messages
    - c) No messages
    - d) Only data
    - **Answer: b) Marker messages**

72. **Initiator sends:**
    - a) No marker
    - b) Marker on all outgoing channels
    - c) Random message
    - d) Single marker
    - **Answer: b) Marker on all outgoing channels**

73. **Process on first marker:**
    - a) Ignores it
    - b) Records state, sends markers
    - c) Random action
    - d) No action
    - **Answer: b) Records state, sends markers**

74. **Channel state recorded:**
    - a) No recording
    - b) Messages between sending and receiving marker
    - c) Random messages
    - d) All messages
    - **Answer: b) Messages between sending and receiving marker**

75. **Chandy-Lamport assumes:**
    - a) Unreliable channels
    - b) FIFO channels, no failures
    - c) Random channels
    - d) No assumptions
    - **Answer: b) FIFO channels, no failures**

## Leader Election in Rings

76. **Chang-Roberts algorithm:**
    - a) Random algorithm
    - b) Leader election in ring
    - c) No election
    - d) Centralized
    - **Answer: b) Leader election in ring**

77. **Chang-Roberts message contains:**
    - a) No data
    - b) Process ID
    - c) Random data
    - d) No ID
    - **Answer: b) Process ID**

78. **In Chang-Roberts, process forwards if:**
    - a) Always
    - b) Received ID greater than own
    - c) Random decision
    - d) Never
    - **Answer: b) Received ID greater than own**

79. **Chang-Roberts worst case:**
    - a) O(n)
    - b) O(n²) messages
    - c) Constant
    - d) Random
    - **Answer: b) O(n²) messages**

80. **Franklin's algorithm:**
    - a) O(n²)
    - b) O(n log n) messages
    - c) Exponential
    - d) Random complexity
    - **Answer: b) O(n log n) messages**

## Termination Detection

81. **Termination detection determines:**
    - a) Random state
    - b) When distributed computation finished
    - c) Never finishes
    - d) No detection
    - **Answer: b) When distributed computation finished**

82. **Dijkstra-Scholten algorithm:**
    - a) Random algorithm
    - b) Termination detection using tree
    - c) No detection
    - d) Ring-based
    - **Answer: b) Termination detection using tree**

83. **Huang's algorithm:**
    - a) No algorithm
    - b) Credit-based termination detection
    - c) Random algorithm
    - d) Tree-based
    - **Answer: b) Credit-based termination detection**

84. **Credit distribution total:**
    - a) Variable
    - b) Constant (initially with initiator)
    - c) Random
    - d) No credit
    - **Answer: b) Constant (initially with initiator)**

85. **Termination when:**
    - a) Random time
    - b) All credit returns to initiator
    - c) Never
    - d) Immediately
    - **Answer: b) All credit returns to initiator**

## Quorum Systems

86. **Quorum system:**
    - a) Single set
    - b) Collection of sets with intersection property
    - c) Random sets
    - d) No sets
    - **Answer: b) Collection of sets with intersection property**

87. **Quorum intersection:**
    - a) May be empty
    - b) Any two quorums intersect
    - c) Random intersection
    - d) No intersection
    - **Answer: b) Any two quorums intersect**

88. **Majority quorum:**
    - a) Random size
    - b) More than half of nodes
    - c) Single node
    - d) All nodes
    - **Answer: b) More than half of nodes**

89. **Grid quorum:**
    - a) Random structure
    - b) Nodes arranged in grid
    - c) Linear structure
    - d) No structure
    - **Answer: b) Nodes arranged in grid**

90. **Quorum systems provide:**
    - a) No benefits
    - b) Consistency with availability
    - c) Random properties
    - d) Single copy
    - **Answer: b) Consistency with availability**
