# Chapter 04: Performance Measures and Optimization - MCQs

## Performance Metrics

1. **Execution time:**
   - a) Random time
   - b) Time to complete task
   - c) No time
   - d) Only throughput
   - **Answer: b) Time to complete task**

2. **Wall-clock time:**
   - a) Random time
   - b) Total elapsed time
   - c) No time
   - d) Only CPU time
   - **Answer: b) Total elapsed time**

3. **CPU time:**
   - a) Random time
   - b) Time CPU spends on task
   - c) No time
   - d) Only wall-clock
   - **Answer: b) Time CPU spends on task**

4. **Throughput:**
   - a) Random metric
   - b) Tasks completed per unit time
   - c) No metric
   - d) Only latency
   - **Answer: b) Tasks completed per unit time**

5. **Latency:**
   - a) Random metric
   - b) Time for single operation
   - c) No metric
   - d) Only throughput
   - **Answer: b) Time for single operation**

6. **Bandwidth:**
   - a) Random metric
   - b) Data transfer rate
   - c) No metric
   - d) Only latency
   - **Answer: b) Data transfer rate**

7. **FLOPS (Floating Point Operations Per Second):**
   - a) Random metric
   - b) Measure of computational speed
   - c) No metric
   - d) Only memory
   - **Answer: b) Measure of computational speed**

8. **MIPS (Million Instructions Per Second):**
   - a) Random metric
   - b) Instruction execution rate
   - c) No metric
   - d) Only FLOPS
   - **Answer: b) Instruction execution rate**

## Speedup and Efficiency

9. **Speedup (S):**
   - a) Random metric
   - b) T_sequential / T_parallel
   - c) No metric
   - d) T_parallel / T_sequential
   - **Answer: b) T_sequential / T_parallel**

10. **Linear speedup:**
    - a) Random speedup
    - b) S = p (p = number of processors)
    - c) S < p
    - d) S > p
    - **Answer: b) S = p (p = number of processors)**

11. **Sublinear speedup:**
    - a) Random speedup
    - b) S < p
    - c) S = p
    - d) S > p
    - **Answer: b) S < p**

12. **Superlinear speedup:**
    - a) Random speedup
    - b) S > p (rare)
    - c) S = p
    - d) S < p
    - **Answer: b) S > p (rare)**

13. **Efficiency (E):**
    - a) Random metric
    - b) E = Speedup / p
    - c) No metric
    - d) E = p / Speedup
    - **Answer: b) E = Speedup / p**

14. **Perfect efficiency:**
    - a) Random efficiency
    - b) E = 1.0 (100%)
    - c) E = 0
    - d) E > 1
    - **Answer: b) E = 1.0 (100%)**

15. **Typical efficiency:**
    - a) Always 100%
    - b) Usually less than 100%
    - c) Random efficiency
    - d) Always > 100%
    - **Answer: b) Usually less than 100%**

## Scalability

16. **Scalability:**
   - a) Random concept
   - b) Performance grows with resources
   - c) No concept
   - d) Performance decreases
   - **Answer: b) Performance grows with resources**

17. **Strong scaling:**
   - a) Random scaling
   - b) Fixed problem size, increase processors
   - c) No scaling
   - d) Only weak
   - **Answer: b) Fixed problem size, increase processors**

18. **Weak scaling:**
   - a) Random scaling
   - b) Problem size grows with processors
   - c) No scaling
   - d) Only strong
   - **Answer: b) Problem size grows with processors**

19. **Scalability graph:**
   - a) Random graph
   - b) Plots speedup vs processors
   - c) No graph
   - d) Only time
   - **Answer: b) Plots speedup vs processors**

20. **Isoefficiency:**
   - a) Random concept
   - b) Problem size to maintain efficiency
   - c) No concept
   - d) Only speedup
   - **Answer: b) Problem size to maintain efficiency**

## Amdahl's Law

21. **Amdahl's Law:**
   - a) Random law
   - b) Speedup limited by sequential portion
   - c) No law
   - d) Unlimited speedup
   - **Answer: b) Speedup limited by sequential portion**

22. **Amdahl's Law formula:**
   - a) Random formula
   - b) S = 1 / (f + (1-f)/p)
   - c) No formula
   - d) S = p
   - **Answer: b) S = 1 / (f + (1-f)/p)**

23. **f in Amdahl's Law:**
   - a) Random variable
   - b) Sequential fraction
   - c) No variable
   - d) Parallel fraction
   - **Answer: b) Sequential fraction**

24. **Maximum speedup (Amdahl):**
   - a) Random speedup
   - b) S_max = 1/f (as p→∞)
   - c) No speedup
   - d) S_max = ∞
   - **Answer: b) S_max = 1/f (as p→∞)**

25. **Amdahl's Law implication:**
   - a) Random implication
   - b) Sequential part limits scalability
   - c) No implication
   - d) Perfect scaling
   - **Answer: b) Sequential part limits scalability**

26. **10% sequential code:**
   - a) Random result
   - b) Max speedup = 10x
   - c) Max speedup = 100x
   - d) Unlimited
   - **Answer: b) Max speedup = 10x**

## Gustafson's Law

27. **Gustafson's Law:**
   - a) Random law
   - b) Scaled speedup with problem size
   - c) No law
   - d) Only Amdahl
   - **Answer: b) Scaled speedup with problem size**

28. **Gustafson's Law formula:**
   - a) Random formula
   - b) S = p - α(p-1)
   - c) No formula
   - d) S = 1/f
   - **Answer: b) S = p - α(p-1)**

29. **α in Gustafson's Law:**
   - a) Random variable
   - b) Sequential fraction in parallel execution
   - c) No variable
   - d) Parallel fraction
   - **Answer: b) Sequential fraction in parallel execution**

30. **Gustafson vs Amdahl:**
   - a) Same law
   - b) Gustafson more optimistic
   - c) Random comparison
   - d) No difference
   - **Answer: b) Gustafson more optimistic**

31. **Gustafson's assumption:**
   - a) Fixed problem size
   - b) Problem size grows with processors
   - c) Random assumption
   - d) No assumption
   - **Answer: b) Problem size grows with processors**

## Performance Analysis Tools

32. **Profiling:**
   - a) Random profiling
   - b) Analyzing program performance
   - c) No profiling
   - d) Only debugging
   - **Answer: b) Analyzing program performance**

33. **gprof:**
   - a) Random tool
   - b) GNU profiler
   - c) No tool
   - d) Only compiler
   - **Answer: b) GNU profiler**

34. **Intel VTune:**
   - a) Random tool
   - b) Performance analysis tool
   - c) No tool
   - d) Only compiler
   - **Answer: b) Performance analysis tool**

35. **TAU (Tuning and Analysis Utilities):**
   - a) Random tool
   - b) Performance analysis framework
   - c) No tool
   - d) Only profiler
   - **Answer: b) Performance analysis framework**

36. **Scalasca:**
   - a) Random tool
   - b) Scalable performance analysis
   - c) No tool
   - d) Only profiler
   - **Answer: b) Scalable performance analysis**

37. **PAPI (Performance API):**
   - a) Random API
   - b) Access hardware performance counters
   - c) No API
   - d) Only software
   - **Answer: b) Access hardware performance counters**

38. **Hardware counters:**
   - a) Random counters
   - b) CPU performance monitoring
   - c) No counters
   - d) Only software
   - **Answer: b) CPU performance monitoring**

39. **Sampling profiler:**
   - a) Random profiler
   - b) Periodic sampling of program state
   - c) No profiler
   - d) Only instrumentation
   - **Answer: b) Periodic sampling of program state**

40. **Instrumentation profiler:**
   - a) Random profiler
   - b) Inserts code to collect data
   - c) No profiler
   - d) Only sampling
   - **Answer: b) Inserts code to collect data**

## Bottlenecks and Optimization

41. **Performance bottleneck:**
   - a) Random bottleneck
   - b) Component limiting performance
   - c) No bottleneck
   - d) All equal
   - **Answer: b) Component limiting performance**

42. **CPU-bound:**
   - a) Random bound
   - b) Limited by computation
   - c) No bound
   - d) Only memory
   - **Answer: b) Limited by computation**

43. **Memory-bound:**
   - a) Random bound
   - b) Limited by memory access
   - c) No bound
   - d) Only CPU
   - **Answer: b) Limited by memory access**

44. **I/O-bound:**
   - a) Random bound
   - b) Limited by input/output
   - c) No bound
   - d) Only CPU
   - **Answer: b) Limited by input/output**

45. **Communication-bound:**
   - a) Random bound
   - b) Limited by inter-process communication
   - c) No bound
   - d) Only computation
   - **Answer: b) Limited by inter-process communication**

46. **Hot spot:**
   - a) Random spot
   - b) Code section consuming most time
   - c) No spot
   - d) All equal
   - **Answer: b) Code section consuming most time**

47. **Critical path:**
   - a) Random path
   - b) Longest execution path
   - c) No path
   - d) Shortest path
   - **Answer: b) Longest execution path**

## Memory Optimization

48. **Cache optimization:**
   - a) Random optimization
   - b) Improve cache utilization
   - c) No optimization
   - d) Avoid cache
   - **Answer: b) Improve cache utilization**

49. **Spatial locality:**
   - a) Random locality
   - b) Access nearby memory locations
   - c) No locality
   - d) Only temporal
   - **Answer: b) Access nearby memory locations**

50. **Temporal locality:**
   - a) Random locality
   - b) Reuse recently accessed data
   - c) No locality
   - d) Only spatial
   - **Answer: b) Reuse recently accessed data**

51. **Loop blocking (tiling):**
   - a) Random technique
   - b) Process data in cache-sized blocks
   - c) No technique
   - d) Only full loops
   - **Answer: b) Process data in cache-sized blocks**

52. **Data alignment:**
   - a) Random alignment
   - b) Align data to cache lines
   - c) No alignment
   - d) Random placement
   - **Answer: b) Align data to cache lines**

53. **False sharing:**
   - a) Random sharing
   - b) Cache line shared by different threads
   - c) No sharing
   - d) True sharing
   - **Answer: b) Cache line shared by different threads**

54. **Padding:**
   - a) Random padding
   - b) Avoid false sharing
   - c) No padding
   - d) Only compression
   - **Answer: b) Avoid false sharing**

55. **Prefetching:**
   - a) Random fetching
   - b) Load data before needed
   - c) No fetching
   - d) Only on-demand
   - **Answer: b) Load data before needed**

## Algorithm Optimization

56. **Algorithmic complexity:**
   - a) Random complexity
   - b) Big-O notation
   - c) No complexity
   - d) Only time
   - **Answer: b) Big-O notation**

57. **Parallel algorithm design:**
   - a) Random design
   - b) Maximize parallelism, minimize communication
   - c) No design
   - d) Only sequential
   - **Answer: b) Maximize parallelism, minimize communication**

58. **Task decomposition:**
   - a) Random decomposition
   - b) Divide work into tasks
   - c) No decomposition
   - d) Only single task
   - **Answer: b) Divide work into tasks**

59. **Data decomposition:**
   - a) Random decomposition
   - b) Partition data across processors
   - c) No decomposition
   - d) Only single partition
   - **Answer: b) Partition data across processors**

60. **Domain decomposition:**
   - a) Random decomposition
   - b) Partition problem domain
   - c) No decomposition
   - d) Only task
   - **Answer: b) Partition problem domain**

61. **Load balancing:**
   - a) Random balancing
   - b) Distribute work evenly
   - c) No balancing
   - d) Uneven distribution
   - **Answer: b) Distribute work evenly**

62. **Static load balancing:**
   - a) Random balancing
   - b) Work distribution at compile/start time
   - c) No balancing
   - d) Only dynamic
   - **Answer: b) Work distribution at compile/start time**

63. **Dynamic load balancing:**
   - a) Random balancing
   - b) Work distribution at runtime
   - c) No balancing
   - d) Only static
   - **Answer: b) Work distribution at runtime**

## Communication Optimization

64. **Communication overhead:**
   - a) Random overhead
   - b) Time spent in communication
   - c) No overhead
   - d) Only computation
   - **Answer: b) Time spent in communication**

65. **Latency hiding:**
   - a) Random hiding
   - b) Overlap communication with computation
   - c) No hiding
   - d) Expose latency
   - **Answer: b) Overlap communication with computation**

66. **Message aggregation:**
   - a) Random aggregation
   - b) Combine small messages
   - c) No aggregation
   - d) Only small messages
   - **Answer: b) Combine small messages**

67. **Collective communication:**
   - a) Random communication
   - b) Group operations (broadcast, reduce)
   - c) No communication
   - d) Only point-to-point
   - **Answer: b) Group operations (broadcast, reduce)**

68. **Asynchronous communication:**
   - a) Random communication
   - b) Non-blocking operations
   - c) No communication
   - d) Only synchronous
   - **Answer: b) Non-blocking operations**

69. **Ghost cells:**
   - a) Random cells
   - b) Replicated boundary data
   - c) No cells
   - d) Only internal
   - **Answer: b) Replicated boundary data**

70. **Halo exchange:**
   - a) Random exchange
   - b) Exchange boundary data
   - c) No exchange
   - d) Only internal
   - **Answer: b) Exchange boundary data**

## Compiler Optimization

71. **Compiler optimization levels:**
   - a) Random levels
   - b) -O0, -O1, -O2, -O3
   - c) No levels
   - d) Only one level
   - **Answer: b) -O0, -O1, -O2, -O3**

72. **Loop unrolling:**
   - a) Random unrolling
   - b) Replicate loop body
   - c) No unrolling
   - d) Only single iteration
   - **Answer: b) Replicate loop body**

73. **Vectorization:**
   - a) Random vectorization
   - b) Convert to SIMD operations
   - c) No vectorization
   - d) Only scalar
   - **Answer: b) Convert to SIMD operations**

74. **Inlining:**
   - a) Random inlining
   - b) Replace function call with body
   - c) No inlining
   - d) Only calls
   - **Answer: b) Replace function call with body**

75. **Dead code elimination:**
   - a) Random elimination
   - b) Remove unused code
   - c) No elimination
   - d) Keep all code
   - **Answer: b) Remove unused code**

76. **Common subexpression elimination:**
   - a) Random elimination
   - b) Reuse computed values
   - c) No elimination
   - d) Recompute always
   - **Answer: b) Reuse computed values**

## Benchmarking

77. **Benchmark:**
   - a) Random benchmark
   - b) Standard test for performance
   - c) No benchmark
   - d) Only development
   - **Answer: b) Standard test for performance**

78. **Linpack:**
   - a) Random benchmark
   - b) Dense linear algebra benchmark
   - c) No benchmark
   - d) Only random
   - **Answer: b) Dense linear algebra benchmark**

79. **HPL (High Performance Linpack):**
   - a) Random benchmark
   - b) Solves dense linear system
   - c) No benchmark
   - d) Only sparse
   - **Answer: b) Solves dense linear system**

80. **HPCG (High Performance Conjugate Gradient):**
   - a) Random benchmark
   - b) Sparse linear algebra benchmark
   - c) No benchmark
   - d) Only dense
   - **Answer: b) Sparse linear algebra benchmark**

81. **NAS Parallel Benchmarks:**
   - a) Random benchmarks
   - b) Suite from NASA
   - c) No benchmarks
   - d) Only single test
   - **Answer: b) Suite from NASA**

82. **SPEC benchmarks:**
   - a) Random benchmarks
   - b) Standard Performance Evaluation Corporation
   - c) No benchmarks
   - d) Only custom
   - **Answer: b) Standard Performance Evaluation Corporation**

83. **Roofline model:**
   - a) Random model
   - b) Visualizes performance bounds
   - c) No model
   - d) Only single metric
   - **Answer: b) Visualizes performance bounds**

## Energy Efficiency

84. **Power consumption:**
   - a) Random consumption
   - b) Energy used per time
   - c) No consumption
   - d) Only performance
   - **Answer: b) Energy used per time**

85. **Energy efficiency:**
   - a) Random efficiency
   - b) Performance per watt
   - c) No efficiency
   - d) Only speed
   - **Answer: b) Performance per watt**

86. **FLOPS per watt:**
   - a) Random metric
   - b) Energy efficiency metric
   - c) No metric
   - d) Only FLOPS
   - **Answer: b) Energy efficiency metric**

87. **DVFS (Dynamic Voltage/Frequency Scaling):**
   - a) Random scaling
   - b) Adjust power consumption
   - c) No scaling
   - d) Fixed always
   - **Answer: b) Adjust power consumption**

88. **Green500 list:**
   - a) Random list
   - b) Ranks energy-efficient supercomputers
   - c) No list
   - d) Only speed
   - **Answer: b) Ranks energy-efficient supercomputers**

## Performance Debugging

89. **Performance bug:**
   - a) Random bug
   - b) Inefficiency in code
   - c) No bug
   - d) Only functional bug
   - **Answer: b) Inefficiency in code**

90. **Performance regression:**
   - a) Random regression
   - b) Performance degradation over time
   - c) No regression
   - d) Always improving
   - **Answer: b) Performance degradation over time**