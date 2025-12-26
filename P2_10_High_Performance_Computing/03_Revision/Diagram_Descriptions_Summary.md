# Diagram Descriptions Summary: High Performance Computing

**Comprehensive visual descriptions of key HPC architectures and concepts. Study these to understand system organization, data flow, and component interactions.**

---

## 1. Flynn's Taxonomy

### SISD (Single Instruction Single Data)
```
Control Unit → Instruction → Processing Unit → Data → Result
```
Sequential von Neumann. One instruction, one data element. Example: 8086. No parallelism.

### SIMD (Single Instruction Multiple Data)
```
					 Control Unit
								|
				 Same Instruction
				/    |    |    \
			PU1  PU2  PU3  PU4
			 |    |    |    |
			D1   D2   D3   D4
```
Single control broadcasts to all PUs. Lock-step execution. Examples: GPUs (SIMT), AVX. Best for data-parallel workloads (vector addition, image processing).

### MISD (Multiple Instruction Single Data)
```
Same Data → I1, I2, I3, I4 → PU1, PU2, PU3, PU4 → Compare Results
```
Rare. Used in fault-tolerant systems (TMR). Space systems, safety-critical.

### MIMD (Multiple Instruction Multiple Data)
```
CU1, CU2, CU3, CU4 (independent)
 |    |    |    |
I1   I2   I3   I4
 |    |    |    |
PU1  PU2  PU3  PU4
 |    |    |    |
D1   D2   D3   D4
```
Most flexible. Independent control and data. Examples: Multicore CPUs, clusters. SPMD: Same program, different data (MPI model).

---

## 2. Memory Architectures

### UMA (Uniform Memory Access)
```
CPU1, CPU2, CPU3, CPU4
 |     |     |     |
Cache, Cache, Cache, Cache
 |     |     |     |
 +-----+-----+-----+
					|
		 System Bus
					|
			 Memory
```
**Description:** Shared bus to single memory. Equal access time. Hardware cache coherence. **Problem:** Bus contention → limited to <32 processors.

### NUMA (Non-Uniform Memory Access)
```
Socket 0              Socket 1
CPUs 0-15            CPUs 16-31
	 |                    |
Local Memory        Local Memory
(Fast ~100ns)       (Fast ~100ns)
	 |                    |
	 +----Interconnect----+
		(Remote ~200-300ns)
```
**Description:** Local fast, remote slow. NUMA factor = Remote/Local (1.5-3.0). Better scalability (100s processors). **Practice:** NUMA-aware allocation, thread pinning.

### Distributed Memory
```
Node 0      Node 1      Node 2      Node 3
CPU|Mem     CPU|Mem     CPU|Mem     CPU|Mem
	|           |           |           |
	+-----------Network (MPI)----------+
```
**Description:** Private memory per node. Explicit message passing (MPI). Excellent scalability (100,000+ processors). Most common for large HPC.

### Hybrid (Modern Clusters)
```
Node 0 (OpenMP within)     Node 1 (OpenMP within)
Socket0 | Socket1          Socket0 | Socket1
CPUs    | CPUs             CPUs    | CPUs
Local   | Local            Local   | Local
	 +---------MPI--------------+
```
**Description:** Shared within node (NUMA), distributed between nodes. **Programming:** OpenMP (intra-node) + MPI (inter-node). Standard for modern HPC.

---

## 3. Cache Coherence: MESI Protocol

### MESI States & Transitions
```
				 INVALID (I)
					^     ^
			Read|     |Write
			Miss|     |Other
					|     |
	 +------+     +------+
	 |                   |
SHARED (S) ←→ EXCLUSIVE (E) → MODIFIED (M)
	 ^           (clean)          (dirty)
	 |              |                |
	 +----Writeback-+----------------+
```

**States:**
- **M (Modified)**: Only copy, dirty, memory stale, must writeback
- **E (Exclusive)**: Only copy, clean, matches memory, can write without invalidation
- **S (Shared)**: Multiple clean copies, write requires invalidation
- **I (Invalid)**: Not valid, must fetch

### False Sharing
```
Cache Line (64 bytes)
[Var A (4B) | Var B (4B) | Padding (56B)]

CPU0 writes A → Modified
CPU1 writes B → Must invalidate CPU0!
Ping-pong → Performance loss

Solution: Pad to separate cache lines
Cache Line 0: [A + pad(60)]  Cache Line 1: [B + pad(60)]
```

---

## 4. Interconnection Networks

### 2D Mesh (4×4 = 16 nodes)
```
N0--N1--N2--N3
|   |   |   |
N4--N5--N6--N7
|   |   |   |
N8--N9--N10-N11
|   |   |   |
N12-N13-N14-N15

Degree: 4 (edges: 2-3)
Diameter: 2(√N-1) = 6
Bisection Width: √N = 4
```
**Path N0→N15:** N0→N1→N2→N3→N7→N11→N15 (6 hops)

### 2D Torus (with wraparound)
```
(Mesh + horizontal/vertical wraps)

Degree: 4 (all nodes equal)
Diameter: √N = 4
Bisection Width: 2√N = 8
```
**Path N0→N15:** N0→N12→N8→N4→N15 (4 hops, uses wraparound). **Better than mesh!**

### Hypercube (3D, N=8)
```
		N4------N5
		/|      /|
	 / |     / |
	N6------N7 |
	|  N0---|--N1
	| /     | /
	|/      |/
	N2------N3

Binary: N0=000, N1=001, ..., N7=111
Neighbors differ in 1 bit:
N0(000) → N1(001), N2(010), N4(100)

Degree: n = log₂N = 3
Diameter: n = 3
Bisection Width: N/2 = 4
```
**For N=64:** Degree=6, Diameter=6, BW=32. **Routing N0→N7:** 000→001→011→111 (flip one bit at a time, 3 hops).

### Crossbar Switch
```
		 Out0 Out1 Out2 Out3
In0   X    |    |    |
In1   |    X    |    |
In2   |    |    X    |
In3   |    |    |    X

Non-blocking, O(1) latency, O(N²) cost
```
**Use:** Small systems, GPU memory controllers.

### Omega Network (N=8, 3 stages)
```
Stage0  Stage1  Stage2
I0─┬─S0─┬─S4─┬─O0
I1─┘   └┐  └┐O1
I2─┬─S1──X─S5─X─O2
I3─┘    ┌┘  ┌┘O3
I4─┬─S2─┴─S6─┴─O4
I5─┘       └┐O5
I6─┬─S3──┐  └┐O6
I7─┘     └───┘O7

Stages: log₂N = 3
Switches/stage: N/2 = 4
Cost: O(N log N)
Blocking network
```

---

## 5. Processor Architectures

### Multicore CPU (Latency-Oriented)
```
Core0    Core1
ALU/FPU  ALU/FPU
L1 32KB  L1 32KB
	 |        |
	 +--L2----+
			 |
	Shared L3 8MB
			 |
Memory Controller
			 |
		DRAM

Features: Few cores, large caches, complex (OOO), best for sequential/branch-heavy
```

### Manycore GPU (Throughput-Oriented)
```
SM0     SM1    ...  SMN
64 CUDA 64 CUDA ... 64 CUDA
Shared  Shared  ... Shared
48KB    48KB    ... 48KB
	 |      |          |
	 +------L2 6MB-----+
					|
	Global Memory 40GB
	(1500 GB/s bandwidth)

Features: 1000s cores, small caches, simple (in-order), best for data-parallel/high arithmetic
```

---

## 6. Programming Models

### OpenMP Fork-Join
```
Master Thread
		 |
		 | #pragma omp parallel
		 |
	Fork
		 |
Thread0 Thread1 Thread2 Thread3
	|       |       |       |
	(Parallel Region)
	|       |       |       |
	Join (barrier)
		 |
Master continues
```
**Example:** `#pragma omp parallel for` divides loop iterations equally among threads.

### MPI Communication Patterns

**Broadcast (MPI_Bcast):**
```
Root[Data]
	|
	+----+----+
	|    |    |
 P1   P2   P3
[Data][Data][Data]
```

**Reduce (MPI_Reduce, SUM):**
```
P0[10] P1[20] P2[30] P3[40]
	|      |      |      |
	+------+------+------+
				 |
		MPI_SUM
				 |
		 Root[100]
```

**Gather (MPI_Gather):**
```
P0[A] P1[B] P2[C] P3[D]
	|     |     |     |
	+-----+-----+-----+
				 |
		 Root[A,B,C,D]
```

**Scatter (MPI_Scatter):**
```
		Root[A,B,C,D]
				 |
	+------+------+------+
	|      |      |      |
P0[A]  P1[B]  P2[C]  P3[D]
```

### CUDA Thread Hierarchy
```
Grid
 |
 +--Block(0,0)--Block(1,0)--...
			 |
			 +--Warp0(32 threads)
			 |  Thread0-31
			 |
			 +--Warp1(32 threads)
			 |  Thread32-63
			 ...
			 +--WarpN

Memory:
Thread: Registers (fastest, 1 cycle)
				↓
Block:  Shared Memory (fast, ~10 cycles)
				↓
Device: L1/L2 Cache → Global Memory (slow, ~400 cycles)
```
**Index Calculation:** `int i = blockIdx.x * blockDim.x + threadIdx.x;`

---

## 7. Performance Curves

### Amdahl's Law
```
Speedup
	^
20|           P=0.95
	|       ___________  Max = 1/(1-P) = 20×
10|   ___/
	|__/
 1|_________________
	0   10  100 1000  Processors

Key: Serial fraction limits speedup
		 Diminishing returns
```

### Gustafson's Law
```
Speedup
	^
100|                 P=0.95
	 |               /
 50|             /
	 |           /
	 |         /  Near-linear!
	 |       /
	 |_____/
	 0  20  40  60  80 100  Processors

Key: Linear speedup when problem scales
		 More realistic for HPC
```

### Strong vs Weak Scaling
```
Time
 ^
 | Strong (fixed size)
T|\___Real (overhead increases)
 | \
 |  \___Ideal (T/p)
 +---------> Processors

 | Weak (scaled size)
T|___Real (slight increase)
 |___Ideal (constant)
 +---------> Processors
```

### Efficiency
```
Efficiency %
	^
100|___Ideal
	 |   \___
 50|       \___Typical (60-90%)
	 |           \___
	 +-----------------> Processors

E = Speedup / Processors
Decreases due to overhead
```

---

## 8. Key HPC Application Workflows

### Weather Forecasting
```
Initial Conditions
			 ↓
Data Assimilation (Observations)
			 ↓
Numerical Model (PDEs)
			 ↓
[Parallel: Domain Decomposition]
	Node0  Node1  Node2  Node3
	(MPI communication at boundaries)
			 ↓
Time Integration (steps)
			 ↓
Output & Visualization
```

### Molecular Dynamics
```
Initial Configuration (atoms, velocities)
			 ↓
Force Calculation (pairwise interactions)
			 ↓
[Parallel: Spatial Decomposition]
			 ↓
Integration (Newton's equations)
			 ↓
Update Positions/Velocities
			 ↓
Loop for timesteps
			 ↓
Analysis & Visualization
```

### Deep Learning Training
```
Dataset
	↓
[Data Parallelism: Different batches on different GPUs]
GPU0: Batch0  GPU1: Batch1  ...  GPUN: BatchN
	↓             ↓                   ↓
Forward Pass  Forward Pass      Forward Pass
	↓             ↓                   ↓
Loss          Loss                Loss
	↓             ↓                   ↓
Backward      Backward            Backward
	↓             ↓                   ↓
Gradients     Gradients           Gradients
	↓             ↓                   ↓
	+-------------+-------------------+
							↓
				Allreduce (sum gradients)
							↓
				Update Weights
							↓
				Next Iteration
```

---

## Summary: Critical Diagrams for Exam

**Must Know (Priority 1):**
1. Flynn's 4 types (SISD, SIMD, MISD, MIMD)
2. UMA vs NUMA memory organization
3. MESI state diagram with transitions
4. Hypercube with binary addressing
5. OpenMP fork-join model
6. MPI communication patterns (Bcast, Reduce, Gather, Scatter)

**Should Know (Priority 2):**
7. 2D Mesh vs Torus differences
8. Crossbar vs Omega network trade-offs
9. Multicore CPU vs Manycore GPU architecture
10. CUDA thread hierarchy
11. Amdahl's Law vs Gustafson's Law curves
12. False sharing problem and solution

**Good to Know (Priority 3):**
13. Strong vs weak scaling curves
14. Efficiency degradation with processors
15. Application workflow examples

---

**Practice Tip:** Draw each Priority 1 diagram from memory without reference. Time yourself - aim for <2 minutes per diagram. Repeat until perfect. These WILL appear in exams!

**Good luck! 📐🚀**
