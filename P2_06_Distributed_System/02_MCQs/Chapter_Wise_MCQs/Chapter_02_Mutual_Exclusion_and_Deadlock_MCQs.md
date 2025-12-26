# Chapter 02: Mutual Exclusion and Deadlock - MCQs

## Mutual Exclusion Basics

1. **Mutual exclusion ensures:**
   - a) All processes execute simultaneously
   - b) Only one process in critical section at a time
   - c) No process executes
   - d) Random execution
   - **Answer: b) Only one process in critical section at a time**

2. **Critical section is:**
   - a) Non-critical code
   - b) Code accessing shared resources
   - c) Random code
   - d) No code
   - **Answer: b) Code accessing shared resources**

3. **Requirements for mutual exclusion:**
   - a) Single requirement
   - b) Safety, liveness, fairness
   - c) Random requirements
   - d) No requirements
   - **Answer: b) Safety, liveness, fairness**

4. **Safety property means:**
   - a) No safety
   - b) At most one process in critical section
   - c) All processes together
   - d) Random entry
   - **Answer: b) At most one process in critical section**

5. **Liveness property means:**
   - a) Deadlock acceptable
   - b) Every request eventually granted
   - c) No progress
   - d) Random grant
   - **Answer: b) Every request eventually granted**

6. **Fairness property means:**
   - a) Starvation acceptable
   - b) Requests granted in reasonable order
   - c) Random order
   - d) No fairness
   - **Answer: b) Requests granted in reasonable order**

7. **Token-based mutual exclusion:**
   - a) No token
   - b) Process with token enters critical section
   - c) All processes have token
   - d) Random access
   - **Answer: b) Process with token enters critical section**

8. **Permission-based mutual exclusion:**
   - a) No permission
   - b) Process needs permission from others
   - c) Automatic entry
   - d) Random permission
   - **Answer: b) Process needs permission from others**

## Centralized Algorithms

9. **Centralized mutual exclusion uses:**
   - a) No coordinator
   - b) Central coordinator/server
   - c) Fully distributed
   - d) Random node
   - **Answer: b) Central coordinator/server**

10. **In centralized approach, coordinator:**
    - a) No role
    - b) Grants/denies access to critical section
    - c) Random decision
    - d) Only observes
    - **Answer: b) Grants/denies access to critical section**

11. **Advantage of centralized approach:**
    - a) No single point of failure
    - b) Simple, fair, easy to implement
    - c) Complex
    - d) Slow always
    - **Answer: b) Simple, fair, easy to implement**

12. **Disadvantage of centralized approach:**
    - a) Very fast
    - b) Single point of failure, bottleneck
    - c) Fully distributed
    - d) No issues
    - **Answer: b) Single point of failure, bottleneck**

13. **Messages in centralized approach per entry/exit:**
    - a) One message
    - b) Three messages (request, grant, release)
    - c) No messages
    - d) Random number
    - **Answer: b) Three messages (request, grant, release)**

## Distributed Algorithms

14. **Lamport's mutual exclusion algorithm:**
    - a) Centralized
    - b) Fully distributed using timestamps
    - c) Token-based
    - d) Random algorithm
    - **Answer: b) Fully distributed using timestamps**

15. **In Lamport's algorithm, requests are:**
    - a) Random order
    - b) Timestamped and totally ordered
    - c) Unordered
    - d) No timestamps
    - **Answer: b) Timestamped and totally ordered**

16. **Lamport's algorithm requires:**
    - a) Single message
    - b) 3(N-1) messages per critical section entry
    - c) No messages
    - d) Two messages only
    - **Answer: b) 3(N-1) messages per critical section entry**

17. **Ricart-Agrawala algorithm:**
    - a) Centralized
    - b) Optimization of Lamport's (2(N-1) messages)
    - c) Token-based
    - d) Random algorithm
    - **Answer: b) Optimization of Lamport's (2(N-1) messages)**

18. **In Ricart-Agrawala, process enters critical section when:**
    - a) Single permission
    - b) Receives permission from all other processes
    - c) Random permission
    - d) No permission
    - **Answer: b) Receives permission from all other processes**

19. **Ricart-Agrawala optimization:**
    - a) More messages
    - b) Eliminates release messages
    - c) Adds messages
    - d) No optimization
    - **Answer: b) Eliminates release messages**

20. **Maekawa's algorithm uses:**
    - a) All processes
    - b) Voting sets (quorums)
    - c) Single process
    - d) Random set
    - **Answer: b) Voting sets (quorums)**

21. **Maekawa's algorithm requires:**
    - a) All permissions
    - b) Permission from subset (√N processes)
    - c) Single permission
    - d) Random number
    - **Answer: b) Permission from subset (√N processes)**

22. **Maekawa's message complexity:**
    - a) 3(N-1)
    - b) 3√N messages
    - c) N messages
    - d) Random number
    - **Answer: b) 3√N messages**

## Token Ring Algorithm

23. **Token ring algorithm:**
    - a) Random topology
    - b) Logical ring, token circulates
    - c) No ring
    - d) Centralized
    - **Answer: b) Logical ring, token circulates**

24. **In token ring, process enters critical section:**
    - a) Random time
    - b) When it has the token
    - c) No token needed
    - d) Always
    - **Answer: b) When it has the token**

25. **Token ring advantage:**
    - a) High bandwidth
    - b) No starvation
    - c) Many messages
    - d) Complex
    - **Answer: b) No starvation**

26. **Token ring disadvantage:**
    - a) No issues
    - b) Token lost if process fails
    - c) Very fast
    - d) No circulation
    - **Answer: b) Token lost if process fails**

27. **Token lost problem handled by:**
    - a) Ignore it
    - b) Token regeneration
    - c) No handling
    - d) Random action
    - **Answer: b) Token regeneration**

## Suzuki-Kasami Algorithm

28. **Suzuki-Kasami algorithm is:**
    - a) Permission-based
    - b) Token-based broadcast algorithm
    - c) Centralized
    - d) Random algorithm
    - **Answer: b) Token-based broadcast algorithm**

29. **In Suzuki-Kasami, requesting process:**
    - a) Sends to one
    - b) Broadcasts request to all
    - c) No broadcast
    - d) Random send
    - **Answer: b) Broadcasts request to all**

30. **Suzuki-Kasami message complexity:**
    - a) 3N messages
    - b) N messages for request, 1 for token
    - c) Single message
    - d) Random number
    - **Answer: b) N messages for request, 1 for token**

31. **Suzuki-Kasami token contains:**
    - a) Nothing
    - b) Queue of requesting processes
    - c) Random data
    - d) Only ID
    - **Answer: b) Queue of requesting processes**

## Raymond's Tree Algorithm

32. **Raymond's algorithm uses:**
    - a) Ring topology
    - b) Tree structure
    - c) Random structure
    - d) No structure
    - **Answer: b) Tree structure**

33. **In Raymond's algorithm, token:**
    - a) Broadcasts
    - b) Moves along tree edges
    - c) Random movement
    - d) Static
    - **Answer: b) Moves along tree edges**

34. **Raymond's algorithm advantage:**
    - a) Many messages
    - b) Low message complexity (O(log N))
    - c) High complexity
    - d) Random performance
    - **Answer: b) Low message complexity (O(log N))**

## Deadlock Basics

35. **Deadlock is:**
    - a) Active state
    - b) Processes waiting indefinitely for resources
    - c) Normal operation
    - d) Random state
    - **Answer: b) Processes waiting indefinitely for resources**

36. **Coffman conditions for deadlock (all must hold):**
    - a) Single condition
    - b) Mutual exclusion, Hold and wait, No preemption, Circular wait
    - c) Random conditions
    - d) No conditions
    - **Answer: b) Mutual exclusion, Hold and wait, No preemption, Circular wait**

37. **Mutual exclusion condition:**
    - a) Shareable resources
    - b) Resources not shareable
    - c) All shared
    - d) No resources
    - **Answer: b) Resources not shareable**

38. **Hold and wait condition:**
    - a) Release before request
    - b) Hold resources while waiting for more
    - c) No holding
    - d) No waiting
    - **Answer: b) Hold resources while waiting for more**

39. **No preemption condition:**
    - a) Preemption allowed
    - b) Resources cannot be forcibly taken
    - c) Always preempt
    - d) No resources
    - **Answer: b) Resources cannot be forcibly taken**

40. **Circular wait condition:**
    - a) Linear wait
    - b) Circular chain of waiting processes
    - c) No wait
    - d) Random wait
    - **Answer: b) Circular chain of waiting processes**

41. **Resource allocation graph (RAG) has:**
    - a) Random nodes
    - b) Process nodes and resource nodes
    - c) Single node
    - d) No nodes
    - **Answer: b) Process nodes and resource nodes**

42. **In RAG, edge from process to resource means:**
    - a) Resource held
    - b) Process requesting resource
    - c) Random edge
    - d) No meaning
    - **Answer: b) Process requesting resource**

43. **In RAG, edge from resource to process means:**
    - a) Request
    - b) Resource assigned to process
    - c) Random edge
    - d) No meaning
    - **Answer: b) Resource assigned to process**

44. **Cycle in RAG with single instance:**
    - a) No deadlock
    - b) Deadlock exists
    - c) Random state
    - d) No meaning
    - **Answer: b) Deadlock exists**

45. **Cycle in RAG with multiple instances:**
    - a) Always deadlock
    - b) Possible deadlock, not certain
    - c) Never deadlock
    - d) Random state
    - **Answer: b) Possible deadlock, not certain**

## Deadlock Prevention

46. **Deadlock prevention:**
    - a) Allows deadlock
    - b) Ensures at least one Coffman condition cannot hold
    - c) Random approach
    - d) No prevention
    - **Answer: b) Ensures at least one Coffman condition cannot hold**

47. **Preventing mutual exclusion:**
    - a) Easy always
    - b) Make resources shareable (not always possible)
    - c) Impossible
    - d) Random method
    - **Answer: b) Make resources shareable (not always possible)**

48. **Preventing hold and wait:**
    - a) Allow waiting
    - b) Request all resources at once
    - c) Hold everything
    - d) Random prevention
    - **Answer: b) Request all resources at once**

49. **Preventing no preemption:**
    - a) Never preempt
    - b) Allow preemption of resources
    - c) No resources
    - d) Random preemption
    - **Answer: b) Allow preemption of resources**

50. **Preventing circular wait:**
    - a) Allow circles
    - b) Order resources, request in order
    - c) Random order
    - d) No ordering
    - **Answer: b) Order resources, request in order**

51. **Limitation of prevention:**
    - a) Perfect solution
    - b) Low resource utilization, reduced concurrency
    - c) No limitations
    - d) Always best
    - **Answer: b) Low resource utilization, reduced concurrency**

## Deadlock Avoidance

52. **Deadlock avoidance:**
    - a) Random granting
    - b) System decides if granting keeps system safe
    - c) Always grants
    - d) No decision
    - **Answer: b) System decides if granting keeps system safe**

53. **Safe state:**
    - a) Deadlock exists
    - b) Possible sequence to complete all processes
    - c) Random state
    - d) Unsafe always
    - **Answer: b) Possible sequence to complete all processes**

54. **Unsafe state:**
    - a) Deadlock exists
    - b) May lead to deadlock
    - c) Safe state
    - d) No deadlock possible
    - **Answer: b) May lead to deadlock**

55. **Banker's algorithm:**
    - a) Random algorithm
    - b) Deadlock avoidance algorithm
    - c) Detection algorithm
    - d) No algorithm
    - **Answer: b) Deadlock avoidance algorithm**

56. **Banker's algorithm uses:**
    - a) No information
    - b) Maximum resource needs declared in advance
    - c) Random data
    - d) No declaration
    - **Answer: b) Maximum resource needs declared in advance**

57. **Banker's algorithm grants request if:**
    - a) Always
    - b) System remains in safe state
    - c) Random decision
    - d) Never
    - **Answer: b) System remains in safe state**

58. **Safety algorithm in Banker's:**
    - a) Random check
    - b) Checks if state is safe
    - c) No checking
    - d) Always safe
    - **Answer: b) Checks if state is safe**

59. **Banker's algorithm limitation:**
    - a) Perfect
    - b) Requires advance knowledge, fixed processes
    - c) No limitations
    - d) Always practical
    - **Answer: b) Requires advance knowledge, fixed processes**

## Deadlock Detection

60. **Deadlock detection:**
    - a) Prevents deadlock
    - b) Allows deadlock, then detects
    - c) Random detection
    - d) No detection
    - **Answer: b) Allows deadlock, then detects**

61. **Single instance detection:**
    - a) Complex algorithm
    - b) Check for cycles in RAG
    - c) Random check
    - d) No detection
    - **Answer: b) Check for cycles in RAG**

62. **Multiple instance detection:**
    - a) RAG only
    - b) Similar to Banker's safety algorithm
    - c) Random algorithm
    - d) No detection
    - **Answer: b) Similar to Banker's safety algorithm**

63. **Wait-for graph:**
    - a) Resource nodes included
    - b) Only process nodes (simplified RAG)
    - c) Random graph
    - d) No graph
    - **Answer: b) Only process nodes (simplified RAG)**

64. **Detection frequency:**
    - a) Never
    - b) Periodically or on request denial
    - c) Once only
    - d) Random timing
    - **Answer: b) Periodically or on request denial**

65. **Overhead of detection:**
    - a) No overhead
    - b) More frequent detection = more overhead
    - c) Constant always
    - d) Random overhead
    - **Answer: b) More frequent detection = more overhead**

## Deadlock Recovery

66. **Recovery from deadlock involves:**
    - a) No action
    - b) Breaking deadlock after detection
    - c) Random action
    - d) Prevention
    - **Answer: b) Breaking deadlock after detection**

67. **Process termination recovery:**
    - a) Keep all processes
    - b) Abort one or more processes
    - c) No termination
    - d) Random termination
    - **Answer: b) Abort one or more processes**

68. **Abort all deadlocked processes:**
    - a) No cost
    - b) Simple but expensive
    - c) Best solution
    - d) Random abort
    - **Answer: b) Simple but expensive**

69. **Abort one process at a time:**
    - a) Single abort
    - b) Minimum cost selection, redetect after each
    - c) Random selection
    - d) No abort
    - **Answer: b) Minimum cost selection, redetect after each**

70. **Process selection criteria for termination:**
    - a) Random selection
    - b) Priority, computation time, resources held
    - c) First process
    - d) No criteria
    - **Answer: b) Priority, computation time, resources held**

71. **Resource preemption recovery:**
    - a) No preemption
    - b) Take resources from processes
    - c) Random action
    - d) Only termination
    - **Answer: b) Take resources from processes**

72. **Selecting victim for preemption:**
    - a) Random victim
    - b) Minimum cost victim
    - c) First process
    - d) Last process
    - **Answer: b) Minimum cost victim**

73. **Rollback in recovery:**
    - a) No rollback
    - b) Return process to safe state
    - c) Forward only
    - d) Random state
    - **Answer: b) Return process to safe state**

74. **Starvation in recovery:**
    - a) No starvation
    - b) Same process always selected as victim
    - c) Fair always
    - d) Random selection
    - **Answer: b) Same process always selected as victim**

75. **Preventing starvation in recovery:**
    - a) Always select same
    - b) Include rollback count in cost
    - c) Random selection
    - d) No prevention
    - **Answer: b) Include rollback count in cost**

## Election Algorithms

76. **Election algorithm:**
    - a) Random selection
    - b) Chooses coordinator among processes
    - c) No selection
    - d) Fixed coordinator
    - **Answer: b) Chooses coordinator among processes**

77. **Bully algorithm:**
    - a) Random election
    - b) Highest ID process becomes coordinator
    - c) Lowest ID wins
    - d) No election
    - **Answer: b) Highest ID process becomes coordinator**

78. **In bully algorithm, process sends:**
    - a) Single message
    - b) Election message to higher ID processes
    - c) Random messages
    - d) No messages
    - **Answer: b) Election message to higher ID processes**

79. **In bully algorithm, if no response:**
    - a) Give up
    - b) Declares itself coordinator
    - c) Random action
    - d) Wait forever
    - **Answer: b) Declares itself coordinator**

80. **Ring algorithm:**
    - a) Random topology
    - b) Election message circulates in ring
    - c) No ring
    - d) Centralized
    - **Answer: b) Election message circulates in ring**

81. **In ring algorithm, election message contains:**
    - a) Single ID
    - b) List of process IDs
    - c) No data
    - d) Random data
    - **Answer: b) List of process IDs**

82. **Ring algorithm selects:**
    - a) Random process
    - b) Highest ID in list
    - c) First in list
    - d) Lowest ID
    - **Answer: b) Highest ID in list**

## Advanced Concepts

83. **Priority inversion:**
    - a) No inversion
    - b) High priority waits for low priority
    - c) Perfect priority
    - d) Random priority
    - **Answer: b) High priority waits for low priority**

84. **Priority inheritance protocol:**
    - a) No inheritance
    - b) Low priority inherits high priority temporarily
    - c) Random priority
    - d) Fixed priority
    - **Answer: b) Low priority inherits high priority temporarily**

85. **Priority ceiling protocol:**
    - a) No ceiling
    - b) Resource has priority ceiling
    - c) Random priority
    - d) No protocol
    - **Answer: b) Resource has priority ceiling**

86. **Phantom deadlock:**
    - a) Real deadlock
    - b) False detection due to delays
    - c) No deadlock
    - d) Random detection
    - **Answer: b) False detection due to delays**

87. **Livelock:**
    - a) Deadlock
    - b) Processes active but no progress
    - c) Normal progress
    - d) Random behavior
    - **Answer: b) Processes active but no progress**

88. **Starvation:**
    - a) All processes execute
    - b) Process never gets resources
    - c) Fair allocation
    - d) Random allocation
    - **Answer: b) Process never gets resources**

89. **Dining philosophers problem illustrates:**
    - a) Random problem
    - b) Deadlock and synchronization issues
    - c) No issues
    - d) Simple synchronization
    - **Answer: b) Deadlock and synchronization issues**

90. **Solutions to dining philosophers:**
    - a) No solution
    - b) Asymmetric solution, resource ordering, semaphores
    - c) Random solution
    - d) Single solution
    - **Answer: b) Asymmetric solution, resource ordering, semaphores**
