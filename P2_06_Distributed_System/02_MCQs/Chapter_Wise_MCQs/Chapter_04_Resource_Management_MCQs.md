# Chapter 04: Resource Management - MCQs

## Resource Management Basics

1. **Resource management in distributed systems involves:**
   - a) Single resource
   - b) Efficient allocation and usage of resources
   - c) Random allocation
   - d) No management
   - **Answer: b) Efficient allocation and usage of resources**

2. **Types of resources include:**
   - a) Single type
   - b) CPU, memory, files, devices, network
   - c) Random resources
   - d) No resources
   - **Answer: b) CPU, memory, files, devices, network**

3. **Resource allocation strategies:**
   - a) Single strategy
   - b) Static, dynamic, centralized, distributed
   - c) Random strategies
   - d) No strategies
   - **Answer: b) Static, dynamic, centralized, distributed**

4. **Static allocation:**
   - a) Changes during execution
   - b) Resources allocated before execution
   - c) Random allocation
   - d) No allocation
   - **Answer: b) Resources allocated before execution**

5. **Dynamic allocation:**
   - a) Fixed allocation
   - b) Resources allocated during execution
   - c) Random allocation
   - d) No allocation
   - **Answer: b) Resources allocated during execution**

## Distributed File Systems

6. **Distributed File System (DFS):**
   - a) Local file system
   - b) Files stored across multiple machines
   - c) Single machine
   - d) No files
   - **Answer: b) Files stored across multiple machines**

7. **DFS goals:**
   - a) Single goal
   - b) Transparency, scalability, fault tolerance
   - c) Random goals
   - d) No goals
   - **Answer: b) Transparency, scalability, fault tolerance**

8. **Location transparency in DFS:**
   - a) Shows location
   - b) Hides physical file location
   - c) Random location
   - d) No hiding
   - **Answer: b) Hides physical file location**

9. **Replication in DFS provides:**
   - a) No benefits
   - b) Fault tolerance and performance
   - c) Random benefits
   - d) Only complexity
   - **Answer: b) Fault tolerance and performance**

10. **Caching in DFS:**
    - a) No caching
    - b) Store frequently used data locally
    - c) Random storage
    - d) Remote only
    - **Answer: b) Store frequently used data locally**

11. **Cache consistency problem:**
    - a) No problem
    - b) Multiple cached copies may be inconsistent
    - c) Always consistent
    - d) Single copy
    - **Answer: b) Multiple cached copies may be inconsistent**

12. **Write-through cache:**
    - a) Delayed write
    - b) Writes immediately to server
    - c) Random write
    - d) No write
    - **Answer: b) Writes immediately to server**

13. **Write-back cache:**
    - a) Immediate write
    - b) Writes to cache, later to server
    - c) No write
    - d) Random write
    - **Answer: b) Writes to cache, later to server**

## NFS (Network File System)

14. **NFS is:**
    - a) Local file system
    - b) Distributed file system protocol
    - c) Random protocol
    - d) No protocol
    - **Answer: b) Distributed file system protocol**

15. **NFS architecture:**
    - a) Peer-to-peer
    - b) Client-server
    - c) Random architecture
    - d) No architecture
    - **Answer: b) Client-server**

16. **NFS protocol is:**
    - a) Stateful
    - b) Stateless
    - c) Random protocol
    - d) No protocol
    - **Answer: b) Stateless**

17. **NFS stateless advantage:**
    - a) Complex recovery
    - b) Simple crash recovery
    - c) No advantage
    - d) Random benefit
    - **Answer: b) Simple crash recovery**

18. **NFS uses:**
    - a) TCP only
    - b) RPC over UDP/TCP
    - c) No protocol
    - d) Random protocol
    - **Answer: b) RPC over UDP/TCP**

19. **NFS file handle:**
    - a) Random ID
    - b) Unique identifier for file
    - c) No ID
    - d) Variable ID
    - **Answer: b) Unique identifier for file**

20. **NFS mounting:**
    - a) No mounting
    - b) Remote directory mounted locally
    - c) Random mount
    - d) Only local
    - **Answer: b) Remote directory mounted locally**

## AFS (Andrew File System)

21. **AFS designed for:**
    - a) Small scale
    - b) Large-scale campus environments
    - c) Random use
    - d) No design
    - **Answer: b) Large-scale campus environments**

22. **AFS caching:**
    - a) No caching
    - b) Whole file caching on local disk
    - c) Block caching
    - d) Random caching
    - **Answer: b) Whole file caching on local disk**

23. **AFS callback mechanism:**
    - a) No callbacks
    - b) Server notifies client of file changes
    - c) Random notification
    - d) Client polls
    - **Answer: b) Server notifies client of file changes**

24. **AFS namespace:**
    - a) Local only
    - b) Single global namespace
    - c) Random namespace
    - d) No namespace
    - **Answer: b) Single global namespace**

25. **AFS scalability:**
    - a) Poor scalability
    - b) Better than NFS
    - c) Random scalability
    - d) No scalability
    - **Answer: b) Better than NFS**

## Google File System (GFS)

26. **GFS designed for:**
    - a) Small files
    - b) Large files, big data
    - c) Random files
    - d) No files
    - **Answer: b) Large files, big data**

27. **GFS architecture has:**
    - a) No master
    - b) Single master, multiple chunkservers
    - c) Multiple masters
    - d) Random architecture
    - **Answer: b) Single master, multiple chunkservers**

28. **GFS chunk size:**
    - a) Small (4KB)
    - b) Large (64MB)
    - c) Variable
    - d) No chunks
    - **Answer: b) Large (64MB)**

29. **GFS master stores:**
    - a) All data
    - b) Metadata only
    - c) Random data
    - d) No data
    - **Answer: b) Metadata only**

30. **GFS replication:**
    - a) No replication
    - b) Each chunk replicated (typically 3 copies)
    - c) Single copy
    - d) Random copies
    - **Answer: b) Each chunk replicated (typically 3 copies)**

31. **GFS consistency model:**
    - a) Strong consistency
    - b) Relaxed consistency
    - c) No consistency
    - d) Random model
    - **Answer: b) Relaxed consistency**

## Hadoop Distributed File System (HDFS)

32. **HDFS inspired by:**
    - a) NFS
    - b) GFS
    - c) AFS
    - d) Random system
    - **Answer: b) GFS**

33. **HDFS NameNode:**
    - a) Stores data
    - b) Manages metadata
    - c) Random node
    - d) No role
    - **Answer: b) Manages metadata**

34. **HDFS DataNode:**
    - a) Stores metadata
    - b) Stores actual data blocks
    - c) Random storage
    - d) No storage
    - **Answer: b) Stores actual data blocks**

35. **HDFS block size:**
    - a) 4KB
    - b) 128MB (default)
    - c) 1KB
    - d) Variable always
    - **Answer: b) 128MB (default)**

36. **HDFS write-once:**
    - a) Multiple writes
    - b) Files written once, read many
    - c) Random writes
    - d) No writes
    - **Answer: b) Files written once, read many**

37. **HDFS replication factor:**
    - a) One
    - b) Configurable (default 3)
    - c) Fixed at 10
    - d) Random
    - **Answer: b) Configurable (default 3)**

## Load Balancing

38. **Load balancing distributes:**
    - a) Single task
    - b) Work across multiple resources
    - c) Random work
    - d) No work
    - **Answer: b) Work across multiple resources**

39. **Load balancing goals:**
    - a) Imbalance
    - b) Maximize throughput, minimize response time
    - c) Random goals
    - d) No goals
    - **Answer: b) Maximize throughput, minimize response time**

40. **Static load balancing:**
    - a) Dynamic decisions
    - b) Decisions at compile/start time
    - c) Random decisions
    - d) No decisions
    - **Answer: b) Decisions at compile/start time**

41. **Dynamic load balancing:**
    - a) Fixed decisions
    - b) Runtime decisions based on load
    - c) Random decisions
    - d) No decisions
    - **Answer: b) Runtime decisions based on load**

42. **Centralized load balancing:**
    - a) Fully distributed
    - b) Central entity makes decisions
    - c) Random decisions
    - d) No decisions
    - **Answer: b) Central entity makes decisions**

43. **Distributed load balancing:**
    - a) Central control
    - b) Decisions distributed among nodes
    - c) Single node
    - d) No decisions
    - **Answer: b) Decisions distributed among nodes**

44. **Load balancing algorithms include:**
    - a) Single algorithm
    - b) Round-robin, least connections, random
    - c) Random algorithms
    - d) No algorithms
    - **Answer: b) Round-robin, least connections, random**

45. **Round-robin:**
    - a) Random selection
    - b) Distribute requests in circular order
    - c) Single server
    - d) No distribution
    - **Answer: b) Distribute requests in circular order**

46. **Least connections:**
    - a) Most loaded
    - b) Send to server with fewest connections
    - c) Random server
    - d) Fixed server
    - **Answer: b) Send to server with fewest connections**

47. **Load information types:**
    - a) Single type
    - b) CPU, memory, network, queue length
    - c) Random information
    - d) No information
    - **Answer: b) CPU, memory, network, queue length**

## Task Scheduling

48. **Task scheduling assigns:**
    - a) Random tasks
    - b) Tasks to processors
    - c) No tasks
    - d) Single task
    - **Answer: b) Tasks to processors**

49. **Scheduling goals:**
    - a) Random goals
    - b) Minimize makespan, maximize utilization
    - c) Single goal
    - d) No goals
    - **Answer: b) Minimize makespan, maximize utilization**

50. **Makespan is:**
    - a) Random time
    - b) Total execution time
    - c) Single task time
    - d) No time
    - **Answer: b) Total execution time**

51. **Task dependencies:**
    - a) No dependencies
    - b) Some tasks must complete before others
    - c) Random dependencies
    - d) All independent
    - **Answer: b) Some tasks must complete before others**

52. **DAG (Directed Acyclic Graph):**
    - a) Random graph
    - b) Represents task dependencies
    - c) No graph
    - d) Cyclic graph
    - **Answer: b) Represents task dependencies**

53. **List scheduling:**
    - a) Random order
    - b) Priority-based task assignment
    - c) No order
    - d) Single task
    - **Answer: b) Priority-based task assignment**

54. **Critical path:**
    - a) Shortest path
    - b) Longest path in task graph
    - c) Random path
    - d) No path
    - **Answer: b) Longest path in task graph**

55. **Work stealing:**
    - a) No stealing
    - b) Idle processor takes work from busy one
    - c) Random stealing
    - d) Fixed work
    - **Answer: b) Idle processor takes work from busy one**

## Process Migration

56. **Process migration:**
    - a) No movement
    - b) Moving executing process to another node
    - c) Random movement
    - d) Fixed location
    - **Answer: b) Moving executing process to another node**

57. **Reasons for migration:**
    - a) Random reasons
    - b) Load balancing, fault tolerance
    - c) Single reason
    - d) No reasons
    - **Answer: b) Load balancing, fault tolerance**

58. **Strong mobility:**
    - a) No state transfer
    - b) Transfer execution state
    - c) Random mobility
    - d) Static
    - **Answer: b) Transfer execution state**

59. **Weak mobility:**
    - a) Full state
    - b) Transfer code and data only
    - c) Random mobility
    - d) No transfer
    - **Answer: b) Transfer code and data only**

60. **Migration challenges:**
    - a) No challenges
    - b) Residual dependencies, overhead
    - c) Easy always
    - d) Random issues
    - **Answer: b) Residual dependencies, overhead**

61. **Residual dependency:**
    - a) No dependency
    - b) Process depends on original node
    - c) Random dependency
    - d) No connection
    - **Answer: b) Process depends on original node**

## Memory Management

62. **Distributed shared memory (DSM):**
    - a) No sharing
    - b) Shared memory abstraction across network
    - c) Local only
    - d) Random memory
    - **Answer: b) Shared memory abstraction across network**

63. **DSM consistency models:**
    - a) Single model
    - b) Strict, sequential, causal, eventual
    - c) Random models
    - d) No models
    - **Answer: b) Strict, sequential, causal, eventual**

64. **Page-based DSM:**
    - a) Byte-based
    - b) Memory divided into pages
    - c) Random division
    - d) No pages
    - **Answer: b) Memory divided into pages**

65. **False sharing in DSM:**
    - a) True sharing
    - b) Different variables on same page accessed
    - c) Random sharing
    - d) No sharing
    - **Answer: b) Different variables on same page accessed**

66. **Thrashing in DSM:**
    - a) No thrashing
    - b) Excessive page migrations
    - c) Normal operation
    - d) Random behavior
    - **Answer: b) Excessive page migrations**

## Replication Management

67. **Data replication:**
    - a) Single copy
    - b) Multiple copies across sites
    - c) Random copies
    - d) No copies
    - **Answer: b) Multiple copies across sites**

68. **Replication benefits:**
    - a) No benefits
    - b) Availability, performance, fault tolerance
    - c) Random benefits
    - d) Only cost
    - **Answer: b) Availability, performance, fault tolerance**

69. **Replication challenges:**
    - a) No challenges
    - b) Consistency, storage overhead, update propagation
    - c) Easy always
    - d) Random issues
    - **Answer: b) Consistency, storage overhead, update propagation**

70. **Update propagation:**
    - a) No propagation
    - b) Spreading updates to replicas
    - c) Random spreading
    - d) Single copy
    - **Answer: b) Spreading updates to replicas**

71. **Push-based updates:**
    - a) Client pulls
    - b) Server pushes to replicas
    - c) Random updates
    - d) No updates
    - **Answer: b) Server pushes to replicas**

72. **Pull-based updates:**
    - a) Server pushes
    - b) Replicas poll for updates
    - c) Random updates
    - d) No updates
    - **Answer: b) Replicas poll for updates**

73. **Lease-based consistency:**
    - a) No lease
    - b) Temporary rights for period
    - c) Random rights
    - d) Permanent rights
    - **Answer: b) Temporary rights for period**

## Distributed Scheduling Algorithms

74. **First Come First Served (FCFS):**
    - a) Random order
    - b) Tasks scheduled in arrival order
    - c) Priority-based
    - d) No order
    - **Answer: b) Tasks scheduled in arrival order**

75. **Shortest Job First (SJF):**
    - a) Longest first
    - b) Shortest execution time first
    - c) Random selection
    - d) No selection
    - **Answer: b) Shortest execution time first**

76. **Gang scheduling:**
    - a) Single process
    - b) Schedule related processes together
    - c) Random scheduling
    - d) No relation
    - **Answer: b) Schedule related processes together**

77. **Co-scheduling:**
    - a) Random scheduling
    - b) Coordinate scheduling across processors
    - c) No coordination
    - d) Single processor
    - **Answer: b) Coordinate scheduling across processors**

## Resource Discovery

78. **Resource discovery finds:**
    - a) Random resources
    - b) Available resources in system
    - c) No resources
    - d) Single resource
    - **Answer: b) Available resources in system**

79. **Directory-based discovery:**
    - a) No directory
    - b) Central/distributed directory
    - c) Random discovery
    - d) No structure
    - **Answer: b) Central/distributed directory**

80. **Advertisement-based discovery:**
    - a) No advertisement
    - b) Resources advertise availability
    - c) Random advertisement
    - d) No broadcasting
    - **Answer: b) Resources advertise availability**

81. **Query-based discovery:**
    - a) No queries
    - b) Query for specific resources
    - c) Random queries
    - d) No search
    - **Answer: b) Query for specific resources**

## MapReduce

82. **MapReduce is:**
    - a) Random framework
    - b) Programming model for distributed processing
    - c) No model
    - d) Single machine
    - **Answer: b) Programming model for distributed processing**

83. **Map function:**
    - a) Reduces data
    - b) Processes input and emits key-value pairs
    - c) Random function
    - d) No processing
    - **Answer: b) Processes input and emits key-value pairs**

84. **Reduce function:**
    - a) Maps data
    - b) Aggregates values for same key
    - c) Random function
    - d) No aggregation
    - **Answer: b) Aggregates values for same key**

85. **MapReduce shuffle phase:**
    - a) No shuffle
    - b) Sorts and transfers map output to reducers
    - c) Random phase
    - d) No transfer
    - **Answer: b) Sorts and transfers map output to reducers**

86. **MapReduce master:**
    - a) No master
    - b) Coordinates map and reduce tasks
    - c) Random role
    - d) No coordination
    - **Answer: b) Coordinates map and reduce tasks**

87. **MapReduce workers:**
    - a) No workers
    - b) Execute map and reduce tasks
    - c) Random execution
    - d) Only master
    - **Answer: b) Execute map and reduce tasks**

## Resource Monitoring

88. **Resource monitoring tracks:**
    - a) Nothing
    - b) Resource usage and performance
    - c) Random data
    - d) No tracking
    - **Answer: b) Resource usage and performance**

89. **Monitoring approaches:**
    - a) Single approach
    - b) Polling, event-driven, hybrid
    - c) Random approaches
    - d) No approaches
    - **Answer: b) Polling, event-driven, hybrid**

90. **Monitoring overhead should be:**
    - a) Maximum
    - b) Minimal
    - c) Random
    - d) No concern
    - **Answer: b) Minimal**
