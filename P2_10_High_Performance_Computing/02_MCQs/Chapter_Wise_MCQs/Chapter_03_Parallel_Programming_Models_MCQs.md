# Chapter 03: Parallel Programming Models - MCQs

## Programming Model Basics

1. **Parallel programming model:**
   - a) Random model
   - b) Abstraction for writing parallel programs
   - c) No model
   - d) Only sequential
   - **Answer: b) Abstraction for writing parallel programs**

2. **Shared memory programming:**
   - a) Random programming
   - b) Threads access common memory
   - c) No programming
   - d) Only distributed
   - **Answer: b) Threads access common memory**

3. **Distributed memory programming:**
   - a) Random programming
   - b) Processes communicate via messages
   - c) No programming
   - d) Only shared
   - **Answer: b) Processes communicate via messages**

4. **Thread:**
   - a) Random thread
   - b) Lightweight process sharing memory
   - c) No thread
   - d) Only process
   - **Answer: b) Lightweight process sharing memory**

5. **Process:**
   - a) Random process
   - b) Independent execution with own memory
   - c) No process
   - d) Only thread
   - **Answer: b) Independent execution with own memory**

6. **Race condition:**
   - a) Random condition
   - b) Outcome depends on timing
   - c) No condition
   - d) Deterministic always
   - **Answer: b) Outcome depends on timing**

7. **Data race:**
   - a) Random race
   - b) Concurrent access, at least one write
   - c) No race
   - d) Only reads
   - **Answer: b) Concurrent access, at least one write**

8. **Critical section:**
   - a) Random section
   - b) Code accessing shared resource
   - c) No section
   - d) Any code
   - **Answer: b) Code accessing shared resource**

## Synchronization

9. **Synchronization:**
   - a) Random concept
   - b) Coordinating parallel execution
   - c) No concept
   - d) Only async
   - **Answer: b) Coordinating parallel execution**

10. **Mutex (Mutual Exclusion):**
    - a) Random lock
    - b) Ensures only one thread in critical section
    - c) No lock
    - d) Multiple threads
    - **Answer: b) Ensures only one thread in critical section**

11. **Lock:**
    - a) Random lock
    - b) Synchronization primitive
    - c) No lock
    - d) Always open
    - **Answer: b) Synchronization primitive**

12. **Semaphore:**
    - a) Random semaphore
    - b) Counter-based synchronization
    - c) No semaphore
    - d) Only mutex
    - **Answer: b) Counter-based synchronization**

13. **Binary semaphore:**
    - a) Random semaphore
    - b) 0 or 1 value (similar to mutex)
    - c) Multiple values
    - d) No values
    - **Answer: b) 0 or 1 value (similar to mutex)**

14. **Counting semaphore:**
    - a) Random semaphore
    - b) Non-negative integer value
    - c) Only 0 or 1
    - d) No counting
    - **Answer: b) Non-negative integer value**

15. **Barrier:**
    - a) Random barrier
    - b) Wait point for all threads
    - c) No barrier
    - d) Only one thread
    - **Answer: b) Wait point for all threads**

16. **Deadlock:**
    - a) Random deadlock
    - b) Circular wait for resources
    - c) No deadlock
    - d) Always progressing
    - **Answer: b) Circular wait for resources**

17. **Livelock:**
    - a) Random livelock
    - b) Threads active but making no progress
    - c) No livelock
    - d) Only deadlock
    - **Answer: b) Threads active but making no progress**

18. **Atomic operation:**
    - a) Random operation
    - b) Indivisible operation
    - c) No operation
    - d) Interruptible
    - **Answer: b) Indivisible operation**

## OpenMP

19. **OpenMP:**
   - a) Random API
   - b) Open Multi-Processing for shared memory
   - c) No API
   - d) Only distributed
   - **Answer: b) Open Multi-Processing for shared memory**

20. **OpenMP programming model:**
   - a) Random model
   - b) Fork-join model
   - c) No model
   - d) Only message passing
   - **Answer: b) Fork-join model**

21. **OpenMP directive:**
   - a) Random directive
   - b) #pragma omp directive
   - c) No directive
   - d) Only functions
   - **Answer: b) #pragma omp directive**

22. **OpenMP parallel region:**
   - a) Random region
   - b) #pragma omp parallel
   - c) No region
   - d) Only sequential
   - **Answer: b) #pragma omp parallel**

23. **OpenMP for loop:**
   - a) Random loop
   - b) #pragma omp for
   - c) No loop
   - d) Only sequential
   - **Answer: b) #pragma omp for**

24. **OpenMP parallel for:**
   - a) Random directive
   - b) Combines parallel and for
   - c) No directive
   - d) Only parallel
   - **Answer: b) Combines parallel and for**

25. **OpenMP sections:**
   - a) Random sections
   - b) Different code blocks in parallel
   - c) No sections
   - d) Only loops
   - **Answer: b) Different code blocks in parallel**

26. **OpenMP task:**
   - a) Random task
   - b) Explicit task creation
   - c) No task
   - d) Only loops
   - **Answer: b) Explicit task creation**

27. **OpenMP private clause:**
   - a) Random clause
   - b) Each thread has own copy
   - c) No clause
   - d) Only shared
   - **Answer: b) Each thread has own copy**

28. **OpenMP shared clause:**
   - a) Random clause
   - b) Variable shared by all threads
   - c) No clause
   - d) Only private
   - **Answer: b) Variable shared by all threads**

29. **OpenMP reduction clause:**
   - a) Random clause
   - b) Combines results (sum, product, etc.)
   - c) No clause
   - d) No operation
   - **Answer: b) Combines results (sum, product, etc.)**

30. **OpenMP critical directive:**
   - a) Random directive
   - b) Mutual exclusion for code block
   - c) No directive
   - d) No protection
   - **Answer: b) Mutual exclusion for code block**

31. **OpenMP barrier:**
   - a) Random barrier
   - b) #pragma omp barrier
   - c) No barrier
   - d) Only implicit
   - **Answer: b) #pragma omp barrier**

32. **OpenMP schedule clause:**
   - a) Random clause
   - b) Distributes loop iterations
   - c) No clause
   - d) No distribution
   - **Answer: b) Distributes loop iterations**

33. **OpenMP static schedule:**
   - a) Random schedule
   - b) Fixed assignment of iterations
   - c) No schedule
   - d) Only dynamic
   - **Answer: b) Fixed assignment of iterations**

34. **OpenMP dynamic schedule:**
   - a) Random schedule
   - b) Runtime assignment of iterations
   - c) No schedule
   - d) Only static
   - **Answer: b) Runtime assignment of iterations**

35. **OpenMP num_threads:**
   - a) Random clause
   - b) Specifies number of threads
   - c) No clause
   - d) Always default
   - **Answer: b) Specifies number of threads**

## MPI (Message Passing Interface)

36. **MPI:**
   - a) Random interface
   - b) Message Passing Interface standard
   - c) No interface
   - d) Only shared memory
   - **Answer: b) Message Passing Interface standard**

37. **MPI programming model:**
   - a) Random model
   - b) SPMD (Single Program Multiple Data)
   - c) No model
   - d) Only SIMD
   - **Answer: b) SPMD (Single Program Multiple Data)**

38. **MPI_Init:**
   - a) Random function
   - b) Initializes MPI environment
   - c) No function
   - d) Only finalize
   - **Answer: b) Initializes MPI environment**

39. **MPI_Finalize:**
   - a) Random function
   - b) Cleans up MPI environment
   - c) No function
   - d) Only init
   - **Answer: b) Cleans up MPI environment**

40. **MPI_Comm_size:**
   - a) Random function
   - b) Gets number of processes
   - c) No function
   - d) Only rank
   - **Answer: b) Gets number of processes**

41. **MPI_Comm_rank:**
   - a) Random function
   - b) Gets process identifier
   - c) No function
   - d) Only size
   - **Answer: b) Gets process identifier**

42. **MPI rank:**
   - a) Random rank
   - b) Process ID (0 to size-1)
   - c) No rank
   - d) Only negative
   - **Answer: b) Process ID (0 to size-1)**

43. **MPI communicator:**
   - a) Random communicator
   - b) Group of processes (MPI_COMM_WORLD)
   - c) No communicator
   - d) Single process
   - **Answer: b) Group of processes (MPI_COMM_WORLD)**

44. **MPI_Send:**
   - a) Random function
   - b) Blocking send
   - c) No function
   - d) Only receive
   - **Answer: b) Blocking send**

45. **MPI_Recv:**
   - a) Random function
   - b) Blocking receive
   - c) No function
   - d) Only send
   - **Answer: b) Blocking receive**

46. **MPI_Isend:**
   - a) Random function
   - b) Non-blocking send
   - c) No function
   - d) Only blocking
   - **Answer: b) Non-blocking send**

47. **MPI_Irecv:**
   - a) Random function
   - b) Non-blocking receive
   - c) No function
   - d) Only blocking
   - **Answer: b) Non-blocking receive**

48. **MPI_Wait:**
   - a) Random function
   - b) Waits for non-blocking operation
   - c) No function
   - d) No waiting
   - **Answer: b) Waits for non-blocking operation**

49. **MPI_Bcast:**
   - a) Random function
   - b) Broadcast from one to all
   - c) No function
   - d) Only point-to-point
   - **Answer: b) Broadcast from one to all**

50. **MPI_Scatter:**
   - a) Random function
   - b) Distribute array portions
   - c) No function
   - d) Only gather
   - **Answer: b) Distribute array portions**

51. **MPI_Gather:**
   - a) Random function
   - b) Collect data from all processes
   - c) No function
   - d) Only scatter
   - **Answer: b) Collect data from all processes**

52. **MPI_Allgather:**
   - a) Random function
   - b) Gather data to all processes
   - c) No function
   - d) Only one process
   - **Answer: b) Gather data to all processes**

53. **MPI_Reduce:**
   - a) Random function
   - b) Combine data with operation
   - c) No function
   - d) No operation
   - **Answer: b) Combine data with operation**

54. **MPI_Allreduce:**
   - a) Random function
   - b) Reduce and distribute result to all
   - c) No function
   - d) Only one process
   - **Answer: b) Reduce and distribute result to all**

55. **MPI_Barrier:**
   - a) Random function
   - b) Synchronization point
   - c) No function
   - d) No synchronization
   - **Answer: b) Synchronization point**

56. **MPI tag:**
   - a) Random tag
   - b) Message identifier
   - c) No tag
   - d) Only rank
   - **Answer: b) Message identifier**

## CUDA Programming

57. **CUDA:**
   - a) Random platform
   - b) Compute Unified Device Architecture
   - c) No platform
   - d) Only CPU
   - **Answer: b) Compute Unified Device Architecture**

58. **CUDA kernel:**
   - a) Random kernel
   - b) Function executed on GPU
   - c) No kernel
   - d) Only CPU
   - **Answer: b) Function executed on GPU**

59. **__global__ qualifier:**
   - a) Random qualifier
   - b) Marks kernel function
   - c) No qualifier
   - d) Only host
   - **Answer: b) Marks kernel function**

60. **__device__ qualifier:**
   - a) Random qualifier
   - b) Device function callable from GPU
   - c) No qualifier
   - d) Only host
   - **Answer: b) Device function callable from GPU**

61. **__host__ qualifier:**
   - a) Random qualifier
   - b) Host function on CPU
   - c) No qualifier
   - d) Only device
   - **Answer: b) Host function on CPU**

62. **Kernel launch syntax:**
   - a) Random syntax
   - b) kernel<<<grid, block>>>(args)
   - c) No syntax
   - d) Only function call
   - **Answer: b) kernel<<<grid, block>>>(args)**

63. **threadIdx:**
   - a) Random index
   - b) Thread index within block
   - c) No index
   - d) Only block
   - **Answer: b) Thread index within block**

64. **blockIdx:**
   - a) Random index
   - b) Block index within grid
   - c) No index
   - d) Only thread
   - **Answer: b) Block index within grid**

65. **blockDim:**
   - a) Random dimension
   - b) Number of threads per block
   - c) No dimension
   - d) Only grid
   - **Answer: b) Number of threads per block**

66. **gridDim:**
   - a) Random dimension
   - b) Number of blocks in grid
   - c) No dimension
   - d) Only block
   - **Answer: b) Number of blocks in grid**

67. **cudaMalloc:**
   - a) Random function
   - b) Allocate device memory
   - c) No function
   - d) Only host
   - **Answer: b) Allocate device memory**

68. **cudaFree:**
   - a) Random function
   - b) Free device memory
   - c) No function
   - d) Only allocate
   - **Answer: b) Free device memory**

69. **cudaMemcpy:**
   - a) Random function
   - b) Copy between host and device
   - c) No function
   - d) Only allocate
   - **Answer: b) Copy between host and device**

70. **cudaMemcpyHostToDevice:**
   - a) Random direction
   - b) Copy from CPU to GPU
   - c) No direction
   - d) Only device to host
   - **Answer: b) Copy from CPU to GPU**

71. **cudaMemcpyDeviceToHost:**
   - a) Random direction
   - b) Copy from GPU to CPU
   - c) No direction
   - d) Only host to device
   - **Answer: b) Copy from GPU to CPU**

72. **__shared__ memory:**
   - a) Random memory
   - b) Shared within thread block
   - c) No memory
   - d) Only global
   - **Answer: b) Shared within thread block**

73. **__syncthreads():**
   - a) Random function
   - b) Synchronize threads in block
   - c) No function
   - d) No synchronization
   - **Answer: b) Synchronize threads in block**

## Pthreads

74. **Pthreads:**
   - a) Random threads
   - b) POSIX Threads standard
   - c) No threads
   - d) Only OpenMP
   - **Answer: b) POSIX Threads standard**

75. **pthread_create:**
   - a) Random function
   - b) Creates new thread
   - c) No function
   - d) Only join
   - **Answer: b) Creates new thread**

76. **pthread_join:**
   - a) Random function
   - b) Waits for thread termination
   - c) No function
   - d) Only create
   - **Answer: b) Waits for thread termination**

77. **pthread_mutex_lock:**
   - a) Random function
   - b) Acquires mutex
   - c) No function
   - d) Only unlock
   - **Answer: b) Acquires mutex**

78. **pthread_mutex_unlock:**
   - a) Random function
   - b) Releases mutex
   - c) No function
   - d) Only lock
   - **Answer: b) Releases mutex**

79. **pthread_barrier_wait:**
   - a) Random function
   - b) Wait at barrier
   - c) No function
   - d) No synchronization
   - **Answer: b) Wait at barrier**

## Other Programming Models

80. **MapReduce:**
   - a) Random model
   - b) Data-parallel programming model
   - c) No model
   - d) Only shared memory
   - **Answer: b) Data-parallel programming model**

81. **Map phase:**
   - a) Random phase
   - b) Process input key-value pairs
   - c) No phase
   - d) Only reduce
   - **Answer: b) Process input key-value pairs**

82. **Reduce phase:**
   - a) Random phase
   - b) Combine intermediate values
   - c) No phase
   - d) Only map
   - **Answer: b) Combine intermediate values**

83. **OpenCL:**
   - a) Random standard
   - b) Open Computing Language
   - c) No standard
   - d) Only CUDA
   - **Answer: b) Open Computing Language**

84. **SYCL:**
   - a) Random standard
   - b) C++ abstraction for heterogeneous computing
   - c) No standard
   - d) Only C
   - **Answer: b) C++ abstraction for heterogeneous computing**

85. **Partitioned Global Address Space (PGAS):**
   - a) Random model
   - b) Distributed shared memory abstraction
   - c) No model
   - d) Only local memory
   - **Answer: b) Distributed shared memory abstraction**

86. **UPC (Unified Parallel C):**
   - a) Random language
   - b) Extension of C with PGAS
   - c) No language
   - d) Only sequential
   - **Answer: b) Extension of C with PGAS**

87. **Chapel:**
   - a) Random language
   - b) High-level parallel programming language
   - c) No language
   - d) Only low-level
   - **Answer: b) High-level parallel programming language**

## Programming Best Practices

88. **Load balancing:**
   - a) Random balancing
   - b) Distribute work evenly
   - c) No balancing
   - d) Uneven always
   - **Answer: b) Distribute work evenly**

89. **Minimize communication:**
   - a) Random strategy
   - b) Reduce data transfer overhead
   - c) No strategy
   - d) Maximize communication
   - **Answer: b) Reduce data transfer overhead**

90. **Avoid false sharing:**
   - a) Random concept
   - b) Prevent cache line contention
   - c) No concept
   - d) Encourage sharing
   - **Answer: b) Prevent cache line contention**