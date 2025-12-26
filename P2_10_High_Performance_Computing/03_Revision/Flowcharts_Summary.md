# Flowcharts Summary: High Performance Computing

**Comprehensive process flowcharts for HPC application development, parallel algorithms, and optimization workflows.**

---

## Table of Contents
1. HPC Application Development Lifecycle
2. Parallel Algorithm Design Process
3. OpenMP Execution Flow
4. MPI Program Structure
5. CUDA Kernel Execution Workflow
6. Cache Coherence Protocol (MESI) Flow
7. Performance Optimization Workflow
8. Load Balancing Decision Flow
9. MPI Collective Operations Flow
10. GPU Kernel Optimization Process
11. Benchmark Execution Flow
12. Debugging Parallel Programs

---

## 1. HPC Application Development Lifecycle

```
START
	|
	v
Problem Definition
	|
	v
Algorithm Selection
	|
	+---> Serial Implementation
	|          |
	|          v
	|     Serial Testing & Validation
	|          |
	+<---------+
	|
	v
Parallelization Analysis
	|
	+---> Identify Parallelism
	|       - Data parallel?
	|       - Task parallel?
	|       - Pipeline?
	|          |
	+<---------+
	|
	v
Choose Programming Model
	|
	+---> Shared Memory? --> OpenMP
	+---> Distributed Memory? --> MPI
	+---> GPU Accelerated? --> CUDA
	+---> Hybrid? --> OpenMP + MPI
	|
	v
Parallel Implementation
	|
	v
Compilation with Optimization Flags
	|
	v
Correctness Testing
	|
	+---> Pass? --Yes--> Performance Profiling
	|                        |
	+--No--> Debug ----------+
	|
	v
Performance Analysis
	|
	+---> Speedup = T_serial / T_parallel
	+---> Efficiency = Speedup / Processors
	+---> Identify Bottlenecks
	|
	v
Optimization
	|
	+---> Algorithm optimization
	+---> Data structure tuning
	+---> Load balancing
	+---> Communication reduction
	|          |
	+<---------+ (Iterate)
	|
	v
Scalability Testing
	|
	+---> Strong Scaling (fixed problem size)
	+---> Weak Scaling (scaled problem size)
	|
	v
Production Deployment
	|
	v
Monitoring & Maintenance
	|
	v
END
```

---

## 2. Parallel Algorithm Design Process

```
START: Sequential Algorithm
	|
	v
Step 1: Partitioning
	|
	+---> Decompose computation into tasks
	|       - Domain decomposition?
	|       - Functional decomposition?
	|       - Goal: Maximum parallelism
	|
	v
Step 2: Communication Analysis
	|
	+---> Identify data dependencies
	+---> Determine communication patterns
	|       - Point-to-point?
	|       - Collective?
	|       - All-to-all?
	|
	v
Step 3: Agglomeration
	|
	+---> Combine tasks to improve performance
	|       - Reduce communication overhead
	|       - Improve locality
	|       - Balance granularity
	|
	v
Step 4: Mapping
	|
	+---> Assign tasks to processors
	|       - Minimize communication
	|       - Balance load
	|       - Consider locality
	|
	v
Evaluate Design
	|
	+---> Estimate Speedup (Amdahl/Gustafson)
	+---> Check Load Balance
	+---> Analyze Communication Cost
	|
	v
Good? --No--> Redesign (Go to Step 1)
	|
	Yes
	|
	v
Implement Parallel Algorithm
	|
	v
END
```

---

## 3. OpenMP Execution Flow

```
START Program
	|
	v
Master Thread Initialization
	|
	v
Serial Code Execution
	|
	v
#pragma omp parallel
	|
	v
FORK: Create Thread Team
	|
	+---> Thread 0 (Master)
	+---> Thread 1
	+---> Thread 2
	+---> ...
	+---> Thread N-1
	|
	v
Parallel Region Execution
	|
	+---> Work Sharing Construct?
	|       |
	|       +---> #pragma omp for
	|       |       - Divide iterations
	|       |       - Static/Dynamic schedule
	|       |
	|       +---> #pragma omp sections
	|       |       - Different code blocks
	|       |
	|       +---> #pragma omp single
	|               - Execute by one thread
	|
	v
Synchronization?
	|
	+---> #pragma omp barrier
	|       - Wait for all threads
	|
	+---> #pragma omp critical
	|       - Mutual exclusion
	|
	+---> #pragma omp atomic
	|       - Atomic operation
	|
	+---> reduction clause
	|       - Combine results
	|
	v
End of Parallel Region
	|
	v
JOIN: Implicit Barrier
	|
	+---> All threads wait
	|
	v
Master Thread Continues
	|
	v
More Parallel Regions? --Yes--> #pragma omp parallel
	|
	No
	|
	v
Serial Code
	|
	v
END Program
```

---

## 4. MPI Program Structure

```
START Program
	|
	v
MPI_Init(&argc, &argv)
	|
	v
Get Process Info
	|
	+---> MPI_Comm_rank(MPI_COMM_WORLD, &rank)
	+---> MPI_Comm_size(MPI_COMM_WORLD, &size)
	|
	v
rank == 0? (Root Process)
	|
	Yes ---> Initialize Data
	|        |
	|        v
	|     Distribute Data (MPI_Scatter/Bcast)
	|
	No ----> Receive Data
	|
	v
Local Computation
	|
	v
Communication Needed?
	|
	Yes ---> Point-to-Point?
	|          |
	|          Yes ---> MPI_Send/Recv (or Isend/Irecv)
	|          |
	|          No ---> Collective?
	|                   |
	|                   +---> MPI_Bcast (broadcast)
	|                   +---> MPI_Reduce (reduction)
	|                   +---> MPI_Gather (collect)
	|                   +---> MPI_Allreduce (all-to-all)
	|
	v
More Computation? --Yes--> Local Computation
	|
	No
	|
	v
Collect Results at Root
	|
	+---> MPI_Gather/Reduce
	|
	v
rank == 0?
	|
	Yes ---> Process & Output Results
	|
	v
Synchronization (if needed)
	|
	+---> MPI_Barrier
	|
	v
MPI_Finalize()
	|
	v
END Program
```

---

## 5. CUDA Kernel Execution Workflow

```
START (Host Code)
	|
	v
Allocate Host Memory
	|
	+---> malloc() or calloc()
	|
	v
Initialize Data on Host
	|
	v
Allocate Device Memory
	|
	+---> cudaMalloc(&d_ptr, size)
	|
	v
Transfer Data: Host → Device
	|
	+---> cudaMemcpy(d_ptr, h_ptr, size, cudaMemcpyHostToDevice)
	|
	v
Configure Kernel Launch Parameters
	|
	+---> threadsPerBlock = 256
	+---> blocksPerGrid = (N + 255) / 256
	|
	v
Launch Kernel
	|
	+---> kernel<<<blocksPerGrid, threadsPerBlock>>>(args)
	|
	v
[DEVICE EXECUTION BEGINS]
	|
	v
Each Thread Computes Index
	|
	+---> int idx = blockIdx.x * blockDim.x + threadIdx.x
	|
	v
Bounds Check
	|
	+---> if (idx < N)
	|
	v
Memory Access
	|
	+---> Global Memory (slow)
	+---> Shared Memory (fast, if used)
	+---> Registers (fastest)
	|
	v
Computation
	|
	+---> Arithmetic operations
	+---> Function calls
	|
	v
Synchronization Within Block?
	|
	+---> __syncthreads() (if needed)
	|
	v
Write Results to Global Memory
	|
	v
[DEVICE EXECUTION ENDS]
	|
	v
Wait for Kernel Completion (implicit)
	|
	v
Transfer Data: Device → Host
	|
	+---> cudaMemcpy(h_ptr, d_ptr, size, cudaMemcpyDeviceToHost)
	|
	v
Free Device Memory
	|
	+---> cudaFree(d_ptr)
	|
	v
Process Results on Host
	|
	v
Free Host Memory
	|
	v
END
```

---

## 6. Cache Coherence Protocol (MESI) Flow

```
START: Cache Line Access
	|
	v
Current State?
	|
	+---> INVALID (I)
	|       |
	|       v
	|     Read or Write?
	|       |
	|       Read ---> Load from Memory/Cache
	|       |           |
	|       |           v
	|       |         Others have it?
	|       |           |
	|       |           Yes ---> SHARED (S)
	|       |           No ---> EXCLUSIVE (E)
	|       |
	|       Write ---> Load from Memory/Cache
	|                   Invalidate all other copies
	|                   |
	|                   v
	|                 MODIFIED (M)
	|
	+---> SHARED (S)
	|       |
	|       v
	|     Read or Write?
	|       |
	|       Read ---> Hit! (Stay in S)
	|       |
	|       Write ---> Invalidate all other copies
	|                   |
	|                   v
	|                 MODIFIED (M)
	|
	+---> EXCLUSIVE (E)
	|       |
	|       v
	|     Read or Write?
	|       |
	|       Read ---> Hit! (Stay in E)
	|       |
	|       Write ---> No invalidation needed
	|                   |
	|                   v
	|                 MODIFIED (M)
	|
	+---> MODIFIED (M)
					|
					v
				Read or Write?
					|
					Read ---> Hit! (Stay in M)
					|
					Write ---> Update locally (Stay in M)
					|
				Another processor accesses?
					|
					Yes ---> Writeback to Memory
									 |
									 v
								 SHARED (S) or EXCLUSIVE (E)
	|
	v
Eviction?
	|
	+---> If MODIFIED ---> Writeback to Memory
	+---> Else ---> Just evict
	|
	v
INVALID (I)
	|
	v
END
```

---

## 7. Performance Optimization Workflow

```
START: Parallel Program
	|
	v
Profile Application
	|
	+---> gprof, perf, Intel VTune, NVIDIA Nsight
	|
	v
Identify Hotspots
	|
	+---> Which functions consume most time?
	|
	v
Analyze Bottleneck
	|
	+---> Compute-bound?
	|       |
	|       Yes ---> Algorithm Optimization
	|       |           - Better complexity
	|       |           - Reduce operations
	|       |
	|       No ---> Memory-bound?
	|                 |
	|                 Yes ---> Memory Optimization
	|                 |           - Cache blocking
	|                 |           - Data layout (SoA)
	|                 |           - Prefetching
	|                 |
	|                 No ---> Communication-bound?
	|                           |
	|                           Yes ---> Communication Optimization
	|                                       - Reduce message count
	|                                       - Use collectives
	|                                       - Overlap comm/compute
	|
	v
Apply Optimization
	|
	+---> Level 1: Algorithm
	|       - Change algorithm
	|
	+---> Level 2: Data Structure
	|       - AoS → SoA
	|       - Alignment
	|
	+---> Level 3: Compiler
	|       - -O3, -march=native
	|
	+---> Level 4: Code
	|       - Loop unrolling
	|       - Loop fusion
	|       - Vectorization
	|
	+---> Level 5: Parallelism
	|       - Load balancing
	|       - Dynamic scheduling
	|
	v
Measure Performance
	|
	+---> Time execution
	+---> Calculate speedup
	|
	v
Improved? --No--> Try Different Optimization
	|
	Yes
	|
	v
Goal Achieved? --No--> Profile Again
	|
	Yes
	|
	v
Validate Correctness
	|
	v
END: Optimized Program
```

---

## 8. Load Balancing Decision Flow

```
START: Parallel Program Design
	|
	v
Analyze Workload
	|
	v
Work Distribution Predictable?
	|
	Yes ---> Iterations Equal Cost?
	|          |
	|          Yes ---> Use STATIC Scheduling
	|          |           - OpenMP: schedule(static)
	|          |           - MPI: Equal division
	|          |           - Low overhead
	|          |
	|          No ---> But Predictable?
	|                    |
	|                    Yes ---> Use STATIC with calculated chunks
	|                    |
	|                    No ---> (Continue below)
	|
	No ---> Workload Varies Dynamically?
					|
					Yes ---> Task Granularity?
					|          |
					|          Fine-grained ---> Use DYNAMIC Scheduling
					|          |                   - OpenMP: schedule(dynamic, chunk)
					|          |                   - Task queue
					|          |                   - Higher overhead
					|          |
					|          Coarse-grained ---> Use GUIDED Scheduling
					|                                - OpenMP: schedule(guided)
					|                                - Large chunks first
					|                                - Reduces overhead
	|
	v
Monitor Load Imbalance
	|
	+---> Measure time per processor/thread
	+---> Check idle time
	|
	v
Imbalance > 10%?
	|
	Yes ---> Adjust Strategy
	|           - Decrease chunk size
	|           - Redistribute tasks
	|           - Use work stealing
	|
	No ---> Good Balance!
	|
	v
END
```

---

## 9. MPI Collective Operations Flow

### MPI_Bcast (Broadcast)
```
START
	|
	v
rank == root?
	|
	Yes ---> Has data in buffer
	No ----> Buffer ready to receive
	|
	v
MPI_Bcast(buffer, count, datatype, root, comm)
	|
	v
Root sends to all processes
	|
	v
All processes have same data
	|
	v
END
```

### MPI_Reduce (Reduction)
```
START
	|
	v
All processes have local data
	|
	v
MPI_Reduce(sendbuf, recvbuf, count, datatype, op, root, comm)
	|
	+---> op = MPI_SUM / MPI_MAX / MPI_MIN / ...
	|
	v
Library performs reduction
	|
	+---> Typically log(N) steps (tree-based)
	|
	v
Root receives final result
	|
	v
Other processes: recvbuf undefined
	|
	v
END
```

### MPI_Allreduce (All-to-All Reduction)
```
START
	|
	v
All processes have local data
	|
	v
MPI_Allreduce(sendbuf, recvbuf, count, datatype, op, comm)
	|
	v
Library performs reduction
	|
	+---> Typically log(N) steps
	|
	v
All processes receive final result
	|
	v
END
```

---

## 10. GPU Kernel Optimization Process

```
START: Initial CUDA Kernel
	|
	v
Profile Kernel
	|
	+---> NVIDIA Nsight Compute
	+---> Measure: Occupancy, Memory throughput, Compute utilization
	|
	v
Identify Bottleneck
	|
	+---> Memory-bound?
	|       |
	|       Yes ---> Memory Optimization
	|       |           |
	|       |           v
	|       |         Coalescing?
	|       |           - Align memory accesses
	|       |           - Contiguous access pattern
	|       |           |
	|       |           v
	|       |         Use Shared Memory?
	|       |           - Cache frequently accessed data
	|       |           - Reduce global memory accesses
	|       |           |
	|       |           v
	|       |         Bank Conflicts?
	|       |           - Avoid strided access to shared mem
	|       |
	|       No ---> Compute-bound?
	|                 |
	|                 Yes ---> Compute Optimization
	|                 |           |
	|                 |           v
	|                 |         Use Intrinsics?
	|                 |           - __sin, __cos, __exp
	|                 |           |
	|                 |           v
	|                 |         Reduce Divergence?
	|                 |           - Minimize if/else within warps
	|                 |           - Restructure conditionals
	|                 |
	|                 No ---> Latency-bound?
	|                           |
	|                           Yes ---> Occupancy Optimization
	|                                       |
	|                                       v
	|                                     Increase Threads/Block?
	|                                       - More threads hide latency
	|                                       |
	|                                       v
	|                                     Reduce Register Usage?
	|                                       - Allow more warps
	|                                       |
	|                                       v
	|                                     Reduce Shared Memory?
	|                                       - Allow more blocks
	|
	v
Apply Optimization
	|
	v
Measure Performance
	|
	+---> Speedup = Time_before / Time_after
	|
	v
Improved? --No--> Try Different Optimization
	|
	Yes
	|
	v
Validate Correctness
	|
	v
Goal Achieved? --No--> Profile Again
	|
	Yes
	|
	v
END: Optimized Kernel
```

---

## 11. Benchmark Execution Flow

```
START: Benchmark Selection
	|
	v
Choose Benchmark
	|
	+---> LINPACK (TOP500)
	+---> HPCG (memory-bound)
	+---> NAS Parallel Benchmarks
	+---> STREAM (memory bandwidth)
	|
	v
Download & Compile
	|
	+---> Configure for system
	+---> Set problem size
	+---> Enable optimizations (-O3)
	|
	v
Run Baseline (Serial or Small Scale)
	|
	+---> Single processor/core
	+---> Record time T_1
	|
	v
Run Parallel Scaling Study
	|
	+---> p = 1, 2, 4, 8, 16, 32, ...
	+---> For each p:
	|       |
	|       v
	|     Set processors/threads = p
	|       |
	|       v
	|     Run benchmark (multiple iterations)
	|       |
	|       v
	|     Record time T_p
	|       |
	|       v
	|     Calculate:
	|       - Speedup: S_p = T_1 / T_p
	|       - Efficiency: E_p = S_p / p
	|       - FLOPS (if applicable)
	|
	v
Collect Results
	|
	+---> Create tables
	+---> Plot speedup curves
	+---> Plot efficiency curves
	|
	v
Analyze Scalability
	|
	+---> Strong scaling: Fixed problem size
	+---> Weak scaling: Scaled problem size
	+---> Identify scalability limits
	|
	v
Compare with Theory
	|
	+---> Amdahl's Law prediction
	+---> Gustafson's Law prediction
	|
	v
Report Results
	|
	+---> Peak performance
	+---> Sustained performance
	+---> Efficiency at max scale
	|
	v
END
```

---

## 12. Debugging Parallel Programs

```
START: Program with Bug
	|
	v
Type of Bug?
	|
	+---> Correctness (Wrong Results)
	|       |
	|       v
	|     Race Condition?
	|       |
	|       Yes ---> Add Synchronization
	|       |           - OpenMP: critical, atomic
	|       |           - MPI: Barrier
	|       |           - CUDA: __syncthreads()
	|       |
	|       No ---> Deadlock?
	|                 |
	|                 Yes ---> Check Communication Pattern
	|                 |           - Avoid circular waits
	|                 |           - Use MPI_Sendrecv
	|                 |
	|                 No ---> Data Dependency?
	|                           - Verify loop dependencies
	|                           - Check reduction operations
	|
	+---> Performance (Slow)
	|       |
	|       v
	|     Load Imbalance?
	|       |
	|       Yes ---> Dynamic Scheduling
	|       |
	|       No ---> False Sharing?
	|                 |
	|                 Yes ---> Pad Data Structures
	|                 |
	|                 No ---> Excessive Communication?
	|                           - Reduce message count
	|                           - Use collectives
	|
	+---> Crash/Hang
					|
					v
				Out-of-Bounds Access?
					|
					Yes ---> Check Array Indices
					|           - CUDA: Bounds checking
					|
					No ---> Memory Leak?
										- Valgrind
										- cuda-memcheck
	|
	v
Fix Bug
	|
	v
Test Fix
	|
	+---> Run test cases
	+---> Verify correctness
	|
	v
Bug Fixed? --No--> Debug Again
	|
	Yes
	|
	v
END: Working Program
```

---

## Quick Reference: Decision Trees

### When to Use OpenMP vs MPI vs CUDA?
```
START
	|
	v
Problem Type?
	|
	+---> Data Parallel? --Yes--> GPU Available?
	|                               |
	|                               Yes --> CUDA
	|                               No --+
	|                                    |
	+---> Need >1 Node? --Yes--> MPI <--+
	|                               
	+---> Shared Memory Only? --Yes--> OpenMP
	|
	+---> Large Scale HPC? --Yes--> OpenMP + MPI (Hybrid)
	|
	v
END
```

### Optimization Priority
```
START: Slow Program
	|
	v
Profile
	|
	v
1. Algorithm ---> Can you change O(n²) to O(n log n)?
	|                |
	|                Yes --> Do it! (Highest impact)
	|                No --+
	v                     |
2. Data Structure <-----+
	|
	v
3. Compiler Flags --> -O3, -march=native
	|
	v
4. Code-Level --> Loop transformations
	|
	v
5. Memory --> Cache blocking, alignment
	|
	v
6. Parallelization --> Add parallel constructs
	|
	v
END: Optimized
```

---

## Summary: Critical Flowcharts for Exam

**Must Know (Priority 1):**
1. HPC Application Development Lifecycle
2. OpenMP Execution Flow (Fork-Join)
3. MPI Program Structure
4. CUDA Kernel Execution Workflow
5. Performance Optimization Workflow

**Should Know (Priority 2):**
6. Parallel Algorithm Design Process
7. MESI Cache Coherence Flow
8. Load Balancing Decision Flow
9. MPI Collective Operations Flow
10. GPU Kernel Optimization Process

**Good to Know (Priority 3):**
11. Benchmark Execution Flow
12. Debugging Parallel Programs

---

**Exam Tip:** Practice drawing the Priority 1 flowcharts from memory. These capture the essential workflows of HPC development and are frequently tested. Focus on decision points and major steps - you don't need to memorize every detail, but understand the overall process flow.

**Good luck! 📊🎯**
