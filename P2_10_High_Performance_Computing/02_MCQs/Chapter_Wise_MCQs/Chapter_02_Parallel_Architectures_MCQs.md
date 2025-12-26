# Chapter 02: Parallel Architectures - MCQs

## Parallel Architecture Basics

1. **Parallel architecture:**
   - a) Random architecture
   - b) Hardware design supporting parallel execution
   - c) No architecture
   - d) Only sequential
   - **Answer: b) Hardware design supporting parallel execution**

2. **von Neumann architecture:**
   - a) Random architecture
   - b) Stored program, sequential execution
   - c) No architecture
   - d) Only parallel
   - **Answer: b) Stored program, sequential execution**

3. **von Neumann bottleneck:**
   - a) Random bottleneck
   - b) Limited bandwidth between CPU and memory
   - c) No bottleneck
   - d) Unlimited bandwidth
   - **Answer: b) Limited bandwidth between CPU and memory**

4. **Harvard architecture:**
   - a) Random architecture
   - b) Separate instruction and data memory
   - c) No architecture
   - d) Same memory
   - **Answer: b) Separate instruction and data memory**

5. **Instruction pipeline:**
   - a) Random pipeline
   - b) Overlapping instruction execution stages
   - c) No pipeline
   - d) Only sequential
   - **Answer: b) Overlapping instruction execution stages**

6. **Pipeline stages:**
   - a) Random stages
   - b) Fetch, decode, execute, memory, write-back
   - c) No stages
   - d) Single stage
   - **Answer: b) Fetch, decode, execute, memory, write-back**

7. **Pipeline hazards:**
   - a) Random hazards
   - b) Data, control, structural hazards
   - c) No hazards
   - d) Always smooth
   - **Answer: b) Data, control, structural hazards**

## Multiprocessor Systems

8. **Multiprocessor:**
   - a) Random processor
   - b) System with multiple processors
   - c) No processor
   - d) Single processor
   - **Answer: b) System with multiple processors**

9. **Tightly coupled multiprocessor:**
   - a) Random coupling
   - b) Processors share memory
   - c) No coupling
   - d) Only loosely coupled
   - **Answer: b) Processors share memory**

10. **Loosely coupled multiprocessor:**
    - a) Random coupling
    - b) Processors have local memory
    - c) No coupling
    - d) Only tightly coupled
    - **Answer: b) Processors have local memory**

11. **Symmetric Multiprocessing (SMP):**
    - a) Random system
    - b) All processors are equal, shared memory
    - c) No system
    - d) Only asymmetric
    - **Answer: b) All processors are equal, shared memory**

12. **Asymmetric Multiprocessing:**
    - a) Random system
    - b) Master-slave processor relationship
    - c) No system
    - d) Only symmetric
    - **Answer: b) Master-slave processor relationship**

13. **Multicore processor:**
    - a) Random processor
    - b) Multiple cores on single die
    - c) No processor
    - d) Only single core
    - **Answer: b) Multiple cores on single die**

14. **Core:**
    - a) Random unit
    - b) Independent processing unit
    - c) No unit
    - d) Only cache
    - **Answer: b) Independent processing unit**

15. **Chip Multiprocessor (CMP):**
    - a) Random processor
    - b) Same as multicore processor
    - c) No processor
    - d) Only single chip
    - **Answer: b) Same as multicore processor**

16. **Hyper-threading:**
    - a) Random threading
    - b) Simultaneous multithreading (SMT)
    - c) No threading
    - d) Only single thread
    - **Answer: b) Simultaneous multithreading (SMT)**

## Memory Hierarchies

17. **Memory hierarchy:**
   - a) Random hierarchy
   - b) Levels from fast/small to slow/large
   - c) No hierarchy
   - d) Only single level
   - **Answer: b) Levels from fast/small to slow/large**

18. **Registers:**
   - a) Random storage
   - b) Fastest memory in processor
   - c) No storage
   - d) Slowest memory
   - **Answer: b) Fastest memory in processor**

19. **L1 cache:**
   - a) Random cache
   - b) Smallest, fastest cache level
   - c) No cache
   - d) Largest cache
   - **Answer: b) Smallest, fastest cache level**

20. **L2 cache:**
   - a) Random cache
   - b) Larger than L1, shared or per-core
   - c) No cache
   - d) Only L1
   - **Answer: b) Larger than L1, shared or per-core**

21. **L3 cache:**
   - a) Random cache
   - b) Shared across all cores
   - c) No cache
   - d) Only per-core
   - **Answer: b) Shared across all cores**

22. **Main memory (RAM):**
   - a) Random memory
   - b) Primary storage for running programs
   - c) No memory
   - d) Only cache
   - **Answer: b) Primary storage for running programs**

23. **Cache hit:**
   - a) Random hit
   - b) Data found in cache
   - c) No hit
   - d) Only miss
   - **Answer: b) Data found in cache**

24. **Cache miss:**
   - a) Random miss
   - b) Data not in cache, fetch from memory
   - c) No miss
   - d) Only hit
   - **Answer: b) Data not in cache, fetch from memory**

25. **Cache line:**
   - a) Random line
   - b) Basic unit of cache storage
   - c) No line
   - d) Only byte
   - **Answer: b) Basic unit of cache storage**

26. **Cache coherence protocol:**
   - a) Random protocol
   - b) Maintains consistency (MESI, MOESI)
   - c) No protocol
   - d) Only single cache
   - **Answer: b) Maintains consistency (MESI, MOESI)**

27. **Write-through cache:**
   - a) Random cache
   - b) Write to cache and memory simultaneously
   - c) No cache
   - d) Only write-back
   - **Answer: b) Write to cache and memory simultaneously**

28. **Write-back cache:**
   - a) Random cache
   - b) Write to memory only on eviction
   - c) No cache
   - d) Only write-through
   - **Answer: b) Write to memory only on eviction**

## Shared Memory Architectures

29. **UMA (Uniform Memory Access):**
   - a) Random access
   - b) All processors have equal memory access time
   - c) No access
   - d) Non-uniform
   - **Answer: b) All processors have equal memory access time**

30. **NUMA (Non-Uniform Memory Access):**
   - a) Random access
   - b) Memory access time depends on location
   - c) No access
   - d) Only uniform
   - **Answer: b) Memory access time depends on location**

31. **Local memory in NUMA:**
   - a) Random memory
   - b) Memory directly attached to processor
   - c) No memory
   - d) Only remote
   - **Answer: b) Memory directly attached to processor**

32. **Remote memory in NUMA:**
   - a) Random memory
   - b) Memory attached to other processors
   - c) No memory
   - d) Only local
   - **Answer: b) Memory attached to other processors**

33. **ccNUMA:**
   - a) Random NUMA
   - b) Cache-Coherent NUMA
   - c) No NUMA
   - d) Only UMA
   - **Answer: b) Cache-Coherent NUMA**

34. **COMA:**
   - a) Random architecture
   - b) Cache-Only Memory Architecture
   - c) No architecture
   - d) Only NUMA
   - **Answer: b) Cache-Only Memory Architecture**

## Distributed Memory Architectures

35. **Distributed memory:**
   - a) Random memory
   - b) Each processor has local memory
   - c) No memory
   - d) Only shared
   - **Answer: b) Each processor has local memory**

36. **MPP (Massively Parallel Processor):**
   - a) Random processor
   - b) Hundreds/thousands of processors
   - c) No processor
   - d) Only few
   - **Answer: b) Hundreds/thousands of processors**

37. **Message passing:**
   - a) Random passing
   - b) Communication via explicit messages
   - c) No passing
   - d) Only shared memory
   - **Answer: b) Communication via explicit messages**

38. **Point-to-point communication:**
   - a) Random communication
   - b) Between two specific processes
   - c) No communication
   - d) Only broadcast
   - **Answer: b) Between two specific processes**

39. **Collective communication:**
   - a) Random communication
   - b) Involving group of processes
   - c) No communication
   - d) Only point-to-point
   - **Answer: b) Involving group of processes**

40. **Broadcast:**
   - a) Random operation
   - b) One-to-all communication
   - c) No operation
   - d) Only one-to-one
   - **Answer: b) One-to-all communication**

41. **Scatter:**
   - a) Random operation
   - b) Distribute data portions to processes
   - c) No operation
   - d) Only gather
   - **Answer: b) Distribute data portions to processes**

42. **Gather:**
   - a) Random operation
   - b) Collect data from all processes
   - c) No operation
   - d) Only scatter
   - **Answer: b) Collect data from all processes**

43. **Reduce:**
   - a) Random operation
   - b) Combine data with operation (sum, max)
   - c) No operation
   - d) Only scatter
   - **Answer: b) Combine data with operation (sum, max)**

## Interconnection Networks

44. **Interconnection network:**
   - a) Random network
   - b) Connects processors/memory
   - c) No network
   - d) Only single link
   - **Answer: b) Connects processors/memory**

45. **Network topology:**
   - a) Random topology
   - b) Physical arrangement of connections
   - c) No topology
   - d) Only logical
   - **Answer: b) Physical arrangement of connections**

46. **Bus topology:**
   - a) Random topology
   - b) Shared communication medium
   - c) No topology
   - d) Only point-to-point
   - **Answer: b) Shared communication medium**

47. **Bus disadvantage:**
   - a) Random disadvantage
   - b) Limited scalability
   - c) No disadvantage
   - d) Perfect scalability
   - **Answer: b) Limited scalability**

48. **Crossbar switch:**
   - a) Random switch
   - b) Direct connection between any pair
   - c) No switch
   - d) Only bus
   - **Answer: b) Direct connection between any pair**

49. **Crossbar advantage:**
   - a) Random advantage
   - b) No contention, high bandwidth
   - c) No advantage
   - d) High contention
   - **Answer: b) No contention, high bandwidth**

50. **Crossbar disadvantage:**
   - a) Random disadvantage
   - b) Expensive, O(n²) switches
   - c) No disadvantage
   - d) Only advantages
   - **Answer: b) Expensive, O(n²) switches**

51. **Mesh topology:**
   - a) Random topology
   - b) Regular 2D/3D grid
   - c) No topology
   - d) Only bus
   - **Answer: b) Regular 2D/3D grid**

52. **Torus topology:**
   - a) Random topology
   - b) Mesh with wraparound connections
   - c) No topology
   - d) Only mesh
   - **Answer: b) Mesh with wraparound connections**

53. **Hypercube topology:**
   - a) Random topology
   - b) n-dimensional binary cube
   - c) No topology
   - d) Only 2D
   - **Answer: b) n-dimensional binary cube**

54. **Tree topology:**
   - a) Random topology
   - b) Hierarchical structure
   - c) No topology
   - d) Only flat
   - **Answer: b) Hierarchical structure**

55. **Fat tree:**
   - a) Random tree
   - b) More bandwidth near root
   - c) No tree
   - d) Uniform bandwidth
   - **Answer: b) More bandwidth near root**

56. **InfiniBand:**
   - a) Random network
   - b) High-speed interconnect standard
   - c) No network
   - d) Only Ethernet
   - **Answer: b) High-speed interconnect standard**

57. **Ethernet:**
   - a) Random network
   - b) Common LAN technology
   - c) No network
   - d) Only supercomputers
   - **Answer: b) Common LAN technology**

## Vector Processors

58. **Vector processor:**
   - a) Random processor
   - b) Operates on arrays (vectors)
   - c) No processor
   - d) Only scalar
   - **Answer: b) Operates on arrays (vectors)**

59. **Vector operation:**
   - a) Random operation
   - b) Single instruction on multiple data elements
   - c) No operation
   - d) Only scalar
   - **Answer: b) Single instruction on multiple data elements**

60. **Vector register:**
   - a) Random register
   - b) Holds array of data
   - c) No register
   - d) Only scalar
   - **Answer: b) Holds array of data**

61. **Vectorization:**
   - a) Random process
   - b) Converting loops to vector operations
   - c) No process
   - d) Only scalar
   - **Answer: b) Converting loops to vector operations**

62. **SIMD instructions:**
   - a) Random instructions
   - b) AVX, SSE for vector operations
   - c) No instructions
   - d) Only scalar
   - **Answer: b) AVX, SSE for vector operations**

63. **Vector length:**
   - a) Random length
   - b) Number of elements in vector
   - c) No length
   - d) Always 1
   - **Answer: b) Number of elements in vector**

## GPU Architecture

64. **GPU (Graphics Processing Unit):**
   - a) Random unit
   - b) Massively parallel processor
   - c) No unit
   - d) Only graphics
   - **Answer: b) Massively parallel processor**

65. **GPGPU:**
   - a) Random term
   - b) General-Purpose computing on GPU
   - c) No term
   - d) Only graphics
   - **Answer: b) General-Purpose computing on GPU**

66. **CUDA core:**
   - a) Random core
   - b) Basic processing unit in NVIDIA GPU
   - c) No core
   - d) Only CPU
   - **Answer: b) Basic processing unit in NVIDIA GPU**

67. **Streaming Multiprocessor (SM):**
   - a) Random multiprocessor
   - b) Group of CUDA cores
   - c) No multiprocessor
   - d) Only single core
   - **Answer: b) Group of CUDA cores**

68. **GPU thread:**
   - a) Random thread
   - b) Lightweight execution unit
   - c) No thread
   - d) Only CPU thread
   - **Answer: b) Lightweight execution unit**

69. **Thread block:**
   - a) Random block
   - b) Group of threads executed together
   - c) No block
   - d) Single thread
   - **Answer: b) Group of threads executed together**

70. **Grid:**
   - a) Random grid
   - b) Collection of thread blocks
   - c) No grid
   - d) Only single block
   - **Answer: b) Collection of thread blocks**

71. **Warp:**
   - a) Random warp
   - b) 32 threads executing in lockstep
   - c) No warp
   - d) Only single thread
   - **Answer: b) 32 threads executing in lockstep**

72. **GPU memory hierarchy:**
   - a) Random hierarchy
   - b) Global, shared, local, registers
   - c) No hierarchy
   - d) Only single level
   - **Answer: b) Global, shared, local, registers**

73. **Global memory:**
   - a) Random memory
   - b) Large, slow, accessible by all threads
   - c) No memory
   - d) Fast memory
   - **Answer: b) Large, slow, accessible by all threads**

74. **Shared memory:**
   - a) Random memory
   - b) Fast memory shared within block
   - c) No memory
   - d) Only global
   - **Answer: b) Fast memory shared within block**

## Cluster Architecture

75. **Cluster computing:**
   - a) Random computing
   - b) Networked computers working together
   - c) No computing
   - d) Only single computer
   - **Answer: b) Networked computers working together**

76. **Compute node:**
   - a) Random node
   - b) Server performing computations
   - c) No node
   - d) Only storage
   - **Answer: b) Server performing computations**

77. **Head node:**
   - a) Random node
   - b) Master node managing cluster
   - c) No node
   - d) Only compute
   - **Answer: b) Master node managing cluster**

78. **Storage node:**
   - a) Random node
   - b) Provides file storage
   - c) No node
   - d) Only compute
   - **Answer: b) Provides file storage**

79. **High-availability cluster:**
   - a) Random cluster
   - b) Fault-tolerant, redundant
   - c) No cluster
   - d) Only compute
   - **Answer: b) Fault-tolerant, redundant**

80. **Load-balancing cluster:**
   - a) Random cluster
   - b) Distributes workload evenly
   - c) No cluster
   - d) Uneven always
   - **Answer: b) Distributes workload evenly**

## Advanced Architectures

81. **Heterogeneous architecture:**
   - a) Random architecture
   - b) Mix of different processor types
   - c) No architecture
   - d) Only homogeneous
   - **Answer: b) Mix of different processor types**

82. **CPU-GPU heterogeneous:**
   - a) Random system
   - b) Combines CPU and GPU
   - c) No system
   - d) Only CPU
   - **Answer: b) Combines CPU and GPU**

83. **FPGA (Field Programmable Gate Array):**
   - a) Random array
   - b) Reconfigurable hardware
   - c) No array
   - d) Only fixed
   - **Answer: b) Reconfigurable hardware**

84. **ASIC (Application Specific IC):**
   - a) Random chip
   - b) Custom chip for specific task
   - c) No chip
   - d) General purpose
   - **Answer: b) Custom chip for specific task**

85. **Dataflow architecture:**
   - a) Random architecture
   - b) Execution driven by data availability
   - c) No architecture
   - d) Only control flow
   - **Answer: b) Execution driven by data availability**

86. **Systolic array:**
   - a) Random array
   - b) Regular array of processing elements
   - c) No array
   - d) Irregular
   - **Answer: b) Regular array of processing elements**

87. **Neural network accelerator:**
   - a) Random accelerator
   - b) Hardware optimized for deep learning (TPU)
   - c) No accelerator
   - d) Only CPU
   - **Answer: b) Hardware optimized for deep learning (TPU)**

88. **TPU (Tensor Processing Unit):**
   - a) Random unit
   - b) Google's AI accelerator
   - c) No unit
   - d) Only GPU
   - **Answer: b) Google's AI accelerator**

## Memory Technologies

89. **DDR SDRAM:**
   - a) Random RAM
   - b) Double Data Rate Synchronous DRAM
   - c) No RAM
   - d) Only static
   - **Answer: b) Double Data Rate Synchronous DRAM**

90. **HBM (High Bandwidth Memory):**
   - a) Random memory
   - b) Stacked memory with high bandwidth
   - c) No memory
   - d) Only DDR
   - **Answer: b) Stacked memory with high bandwidth**