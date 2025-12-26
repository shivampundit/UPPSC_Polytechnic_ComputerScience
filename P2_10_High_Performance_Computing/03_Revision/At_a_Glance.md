# At a Glance: High Performance Computing

## Quick Reference for Exam Preparation

### Chapter 1: Introduction to HPC - Key Points

**Definition & Motivation:**
- HPC = Aggregating computing power for massive parallelism (PFLOPS to EFLOPS)
- Needed for: Climate models, drug discovery, AI training, big data analytics
- Grand challenge problems require computational resources beyond traditional computing

**Historical Evolution:**
- 1960s: Mainframes (MFLOPS)
- 1970s: Vector processors (GFLOPS)
- 1990s: Clusters (TFLOPS)
- 2010s: Petascale (PFLOPS)
- 2020s: Exascale (EFLOPS) - Frontier, Aurora

**Flynn's Taxonomy:**
- **SISD**: Single Instruction Single Data (Sequential, von Neumann)
- **SIMD**: Single Instruction Multiple Data (Vector, GPU, AVX)
- **MISD**: Multiple Instruction Single Data (Rare, fault-tolerant)
- **MIMD**: Multiple Instruction Multiple Data (Multicore, clusters, most flexible)

**Parallelism Levels:**
- Bit-level (8→16→32→64 bit)
- Instruction-level (pipelining, superscalar, ILP)
- Data-level (SIMD, vectorization)
- Task-level (MIMD, multithreading)

**HPC vs Traditional:**
- HPC: 1000s processors, TBs memory, PFLOPS, $millions, 10-30 MW
- Traditional: 1-64 cores, GBs memory, GFLOPS, $1000s, 100-500W

**TOP500:**
- Ranks supercomputers by LINPACK benchmark
- Current #1: Frontier (1.194 EFLOPS)
- Updated twice yearly

### Chapter 2: Parallel Architectures - Key Points

**Memory Organization:**
- **Shared Memory**: All processors share address space
	- **UMA**: Uniform access time (bus-based, limited scalability)
	- **NUMA**: Non-uniform access (local fast, remote slow, better scalability)
- **Distributed Memory**: Private memory per processor, message passing
- **Hybrid**: Shared memory nodes + distributed memory network (modern clusters)

**Cache Coherence:**
- **Problem**: Multiple cached copies, need consistency
- **Snooping**: Bus-based, all caches monitor (MESI protocol)
- **Directory**: Scalable, point-to-point messages
- **MESI States**: Modified, Exclusive, Shared, Invalid
- **False Sharing**: Unrelated data in same cache line causes ping-pong

**Interconnection Networks:**
- **Static**: Mesh (D=2√N), Torus (D=√N), Hypercube (D=log N)
- **Dynamic**: Bus (limited), Crossbar (O(N²) cost), Omega (O(N log N))
- **Metrics**: Diameter, bisection width, degree, cost

**Processors:**
- **Multicore**: 2-128 complex cores, shared memory (Intel Xeon, AMD EPYC)
- **Manycore (GPU)**: 1000s simple cores, SIMT, high throughput (NVIDIA A100)

**Systems:**
- **Cluster**: Commodity hardware, distributed memory, MPI, cost-effective
- **Grid**: Geographically distributed, heterogeneous, multiple orgs (declining)
- **Cloud**: On-demand, elastic, pay-per-use (AWS, Azure, GCP)

### Chapter 3: Programming Models - Key Points

**Shared Memory:**
- **Pthreads**: Low-level threads, explicit synchronization (mutexes, condition variables)
- **OpenMP**: Directive-based (#pragma omp), fork-join model, parallel for/sections/tasks
	- Data clauses: shared, private, firstprivate, lastprivate, reduction
	- Synchronization: critical, atomic, barrier

**Distributed Memory:**
- **MPI**: Message passing, SPMD model
	- Point-to-point: MPI_Send, MPI_Recv (blocking), MPI_Isend/Irecv (non-blocking)
	- Collectives: Bcast, Reduce, Allreduce, Gather, Scatter, Allgather

**GPU Programming:**
- **CUDA**: Kernel functions, thread hierarchy (grid > block > thread)
	- Memory: Global (slow, large), Shared (fast, small), Registers (fastest)
	- Synchronization: __syncthreads() within block

**Hybrid:**
- OpenMP (intra-node) + MPI (inter-node)
- MPI_Init_thread for thread safety

### Chapter 4: Performance & Optimization - Key Points

**Performance Metrics:**
- **Speedup**: $S_p = T_1 / T_p$ (ideal = p)
- **Efficiency**: $E_p = S_p / p$ (ideal = 1 = 100%)
- **Scalability**: Strong (fixed size) vs Weak (scaled size)
- **Cost**: $p \times T_p$ (optimal = $T_1$)

**Amdahl's Law** (Fixed Size):
$$S = \frac{1}{(1-P) + P/p}$$
- Max speedup = $1/(1-P)$ as $p \to \infty$
- Even 5% sequential limits to 20× speedup
- Pessimistic, shows importance of reducing serial fraction

**Gustafson's Law** (Scaled Size):
$$S = (1-P) + p \times P$$
- Linear speedup possible with scaled problems
- Optimistic, more realistic for many HPC applications
- Weak scaling approach

**Benchmarks:**
- **LINPACK (HPL)**: Dense linear algebra, TOP500 basis, high efficiency
- **HPCG**: Sparse, memory-bound, more realistic (1-10% of peak)
- **NAS**: Application kernels (EP, MG, CG, FT, IS, BT, SP, LU)

**Optimization Techniques:**
- **Algorithm**: Better complexity (O(n²) → O(n log n))
- **Data structures**: SoA vs AoS, cache-friendly layouts
- **Compiler**: -O2/-O3, -march=native, -ftree-vectorize
- **Code**: Loop unrolling, fusion, interchange, blocking/tiling
- **Cache**: Temporal/spatial locality, blocking for reuse
- **Memory**: NUMA-aware, prefetching, avoid false sharing
- **Communication**: Reduce message count, overlap with compute, use collectives
- **Load balancing**: Static vs dynamic scheduling
- **GPU**: Coalescing, shared memory, occupancy, minimize divergence

### Chapter 5: Applications & Trends - Key Points

**Scientific Computing:**
- **Weather/Climate**: CESM, ECMWF (50+ PFLOPS), PDE solvers, data assimilation
- **Molecular Dynamics**: GROMACS, LAMMPS, protein folding, drug discovery
- **CFD**: OpenFOAM, Navier-Stokes, aerospace, automotive design
- **Astrophysics**: N-body, LIGO gravitational waves, galaxy formation
- **Quantum Chemistry**: DFT, VASP, molecular properties
- **Genomics**: Sequencing, AlphaFold, BLAST, variant calling

**AI/ML:**
- **Deep Learning**: GPT-3 (175B params, $10M training, 10K GPUs)
- **Parallelism**: Data, model, pipeline, ZeRO optimizer
- **Hardware**: NVIDIA A100/H100, Google TPU, AMD MI300

**Big Data:**
- **MapReduce/Hadoop**: Distributed processing, HDFS, Spark
- **Graph Analytics**: PageRank, social networks, fraud detection
- **Real-time**: Kafka, Flink, streaming analytics

**Current Trends:**
- **Exascale**: Frontier (1.194 EFLOPS, 2022), Aurora (1+ EFLOPS)
- **Green HPC**: 50+ GFLOPS/Watt, renewable energy, efficient cooling
- **AI Accelerators**: TPU, Cerebras, Graphcore, specialized chips
- **Quantum**: Hybrid quantum-classical, NISQ era (50-1000 qubits)
- **Cloud HPC**: AWS ParallelCluster, Azure CycleCloud, elastic resources
- **Edge**: Autonomous vehicles, IoT, low-latency processing
- **Containers**: Singularity/Apptainer for reproducibility

---

## Critical Formulas

### Performance Metrics

**1. Speedup:**
$$S_p = \frac{T_1}{T_p} = \frac{\text{Serial Time}}{\text{Parallel Time with p processors}}$$

**2. Efficiency:**
$$E_p = \frac{S_p}{p} = \frac{T_1}{p \times T_p}$$

**3. Cost:**
$$\text{Cost} = p \times T_p$$

### Amdahl's Law

$$S_p = \frac{1}{(1-P) + \frac{P}{p}}$$

**Maximum Speedup** (as $p \to \infty$):
$$S_{\max} = \frac{1}{1-P}$$

Where:
- $P$ = Parallel fraction
- $(1-P)$ = Sequential fraction
- $p$ = Number of processors

### Gustafson's Law

$$S_p = (1-P) + p \times P$$

Or equivalently:
$$S_p = p - (1-P)(p-1)$$

### Karp-Flatt Metric

$$e = \frac{\frac{1}{S_p} - \frac{1}{p}}{1 - \frac{1}{p}}$$

Estimates serial fraction from measured speedup.

### Interconnection Networks

**Hypercube** (N = 2^n):
- Degree: $d = n = \log_2 N$
- Diameter: $D = n = \log_2 N$
- Bisection Width: $BW = N/2$
- Links: $(N \times n)/2 = (N \times \log_2 N)/2$

**2D Mesh** ($\sqrt{N} \times \sqrt{N}$):
- Diameter: $D = 2(\sqrt{N} - 1)$
- Bisection Width: $BW = \sqrt{N}$
- Links: $2N - 2\sqrt{N}$

**2D Torus** ($\sqrt{N} \times \sqrt{N}$):
- Diameter: $D = \sqrt{N}$ (wraparound)
- Bisection Width: $BW = 2\sqrt{N}$
- Links: $2N$

**Omega Network** (N inputs/outputs):
- Stages: $\log_2 N$
- Switches per stage: $N/2$
- Total switches: $(N/2) \times \log_2 N$

### Performance Units

- **FLOPS**: Floating Point Operations Per Second
- **MFLOPS**: $10^6$ FLOPS
- **GFLOPS**: $10^9$ FLOPS
- **TFLOPS**: $10^{12}$ FLOPS
- **PFLOPS**: $10^{15}$ FLOPS
- **EFLOPS**: $10^{18}$ FLOPS (Exascale)

### NUMA Factor

$$\text{NUMA Factor} = \frac{\text{Remote Memory Access Time}}{\text{Local Memory Access Time}}$$

Typical: 1.5 to 3.0

---

## Quick Comparison Tables

### Flynn's Taxonomy Summary

| Type | Instruction | Data | Examples | Best For |
|------|-------------|------|----------|----------|
| SISD | Single | Single | Old CPUs | Sequential |
| SIMD | Single | Multiple | GPUs, AVX | Data-parallel |
| MISD | Multiple | Single | Fault-tolerant | Redundancy |
| MIMD | Multiple | Multiple | Clusters | General parallel |

### Memory Organization

| Type | Access | Scalability | Coherence | Programming |
|------|--------|-------------|-----------|-------------|
| UMA | Uniform | Limited | Hardware | Easier |
| NUMA | Non-uniform | Good | Hardware | NUMA-aware |
| Distributed | Message-passing | Excellent | N/A | Harder (MPI) |

### Programming Models

| Model | Memory | Difficulty | Scalability | Use Case |
|-------|--------|------------|-------------|----------|
| Pthreads | Shared | Hard | Limited | Fine control |
| OpenMP | Shared | Easy | Limited | Loop parallel |
| MPI | Distributed | Medium | Excellent | Clusters |
| CUDA | Device | Hard | Excellent | GPU data-parallel |
| Hybrid | Both | Medium | Excellent | Modern clusters |

### Amdahl vs Gustafson

| Aspect | Amdahl | Gustafson |
|--------|--------|-----------|
| Problem Size | Fixed | Scaled |
| Speedup | $\frac{1}{(1-P)+P/p}$ | $(1-P)+p \times P$ |
| Max Speedup | $\frac{1}{1-P}$ (limited) | $p$ (linear) |
| Outlook | Pessimistic | Optimistic |
| Applies to | Strong scaling | Weak scaling |

---

## Must-Remember One-Liners

1. **HPC Definition**: Aggregating compute power for massive parallelism, measured in PFLOPS/EFLOPS
2. **Flynn's SIMD**: Single instruction operates on multiple data elements simultaneously (GPUs, vector processors)
3. **Flynn's MIMD**: Multiple independent instruction streams, most flexible (multicore, clusters)
4. **UMA**: Uniform Memory Access - all processors equal access time (bus-based, limited scalability)
5. **NUMA**: Non-Uniform Memory Access - local fast, remote slow (better scalability than UMA)
6. **Cache Coherence**: Ensuring all processors see consistent view of shared memory
7. **MESI Protocol**: Modified, Exclusive, Shared, Invalid - cache coherence states
8. **False Sharing**: Unrelated variables in same cache line cause performance degradation
9. **Hypercube**: Degree = Diameter = log₂N, excellent connectivity but high degree
10. **Crossbar**: Non-blocking O(1) latency but O(N²) cost, limited scalability
11. **Multicore**: Few (2-128) complex cores, latency-oriented, general-purpose
12. **Manycore (GPU)**: 1000s simple cores, throughput-oriented, data-parallel workloads
13. **Beowulf Cluster**: Commodity hardware connected by network, cost-effective HPC
14. **OpenMP**: Directive-based shared memory parallelism (#pragma omp), fork-join model
15. **MPI**: Message Passing Interface, distributed memory standard, SPMD model
16. **CUDA**: NVIDIA GPU programming, kernel functions, thread hierarchy, SIMT execution
17. **Speedup**: Ratio of serial time to parallel time, ideal = number of processors
18. **Efficiency**: Speedup divided by processor count, ideal = 100%
19. **Amdahl's Law**: Max speedup = 1/(1-P), limited by sequential fraction
20. **Gustafson's Law**: Linear speedup possible when problem size scales with processors
21. **Strong Scaling**: Fixed problem size, increase processors
22. **Weak Scaling**: Problem size scales with processors, maintain constant time
23. **LINPACK**: Dense linear algebra benchmark, basis for TOP500 rankings
24. **HPCG**: Sparse memory-bound benchmark, more realistic than LINPACK
25. **Cache Blocking/Tiling**: Process data in chunks that fit in cache, reduces misses
26. **Loop Unrolling**: Reduce loop overhead, enable better pipelining
27. **False Sharing Solution**: Pad structures to cache line boundaries (64 bytes)
28. **MPI_Bcast**: Root sends same data to all processes
29. **MPI_Reduce**: Combine data from all processes to root using operation (sum, max, etc.)
30. **MPI_Allreduce**: Reduce but result available to all processes
31. **OpenMP Reduction**: Each thread computes partial result, combined automatically
32. **OpenMP Critical**: Only one thread executes at a time (mutex-like)
33. **OpenMP Atomic**: Faster than critical for simple operations (x++, x+=y)
34. **CUDA Shared Memory**: Fast on-chip memory shared within block, explicitly managed
35. **CUDA Coalescing**: Adjacent threads access adjacent memory for bandwidth efficiency
36. **Roofline Model**: Identifies compute-bound vs memory-bound performance limits
37. **Exascale**: 10^18 FLOPS, achieved by Frontier (2022) and Aurora (2023)
38. **Green500**: Ranks supercomputers by FLOPS/Watt, energy efficiency focus
39. **TPU**: Google's Tensor Processing Unit, specialized for neural network training
40. **Singularity/Apptainer**: Container technology for HPC, reproducibility without root

---

## Common Exam Question Types

### Type 1: Formula Application

**Speedup/Efficiency Calculation:**
- Given serial time and parallel time, calculate speedup and efficiency
- Example: Serial=100s, Parallel(4 proc)=30s → S=3.33, E=83%

**Amdahl's Law:**
- Given parallel fraction and processor count, find speedup
- Find maximum speedup with infinite processors
- Calculate required parallel fraction for target speedup

**Gustafson's Law:**
- Calculate scaled speedup for weak scaling scenarios
- Compare with Amdahl for same parameters

### Type 2: Architecture Comparison

- UMA vs NUMA vs Distributed memory
- Multicore vs Manycore characteristics
- Cluster vs Grid vs Cloud
- Shared memory vs Distributed memory programming

### Type 3: Network Properties

- Calculate diameter, bisection width for mesh, torus, hypercube
- Compare cost (number of links) for different topologies
- Best topology for specific application requirements

### Type 4: Programming Model Selection

- When to use OpenMP vs MPI vs CUDA
- Identify data-parallel vs task-parallel problems
- Choose synchronization primitive (mutex, barrier, critical, atomic)

### Type 5: Optimization Identification

- Identify bottlenecks from performance data
- Suggest optimization techniques for given scenario
- Order of optimization (algorithm > data structure > compiler > code-level)

### Type 6: Concept Explanation

- Explain Flynn's taxonomy with examples
- Describe cache coherence problem and solutions
- Explain Amdahl's Law implications
- Describe MPI collective operations

### Type 7: Application Matching

- Match HPC application to suitable architecture/programming model
- Example: Weather forecasting → needs what type of HPC system?
- AI training requirements → GPU clusters, data parallelism

---

## Last-Minute Revision Checklist

### Must Know by Heart:

✓ **Flynn's 4 categories** with examples each
✓ **Amdahl's Law formula** and maximum speedup
✓ **Gustafson's Law formula**
✓ **Speedup and Efficiency formulas**
✓ **MESI states** (Modified, Exclusive, Shared, Invalid)
✓ **Hypercube properties**: Degree=Diameter=log₂N
✓ **UMA vs NUMA** key differences
✓ **OpenMP clauses**: shared, private, reduction
✓ **MPI operations**: Send/Recv, Bcast, Reduce, Gather, Scatter
✓ **CUDA thread hierarchy**: Grid > Block > Thread
✓ **TOP500 #1**: Frontier (1.194 EFLOPS)
✓ **Exascale definition**: 10^18 FLOPS
✓ **Cache line size**: 64 bytes (for false sharing)
✓ **Benchmarks**: LINPACK (TOP500), HPCG (memory-bound)
✓ **Optimization order**: Algorithm > Data > Compiler > Code

### Practice Calculations:

✓ Speedup from times: S = T₁/Tₚ
✓ Efficiency: E = S/p
✓ Amdahl with P=0.9, p=1,2,4,8: (memorize values)
✓ Maximum speedup: 1/(1-P)
✓ Hypercube diameter for N=64: log₂(64)=6
✓ Mesh diameter for N=64: 2(√64-1)=14

### Memorize These Numbers:

- **Cache line**: 64 bytes
- **Exascale**: 10^18 FLOPS
- **Frontier**: 1.194 EFLOPS (TOP500 #1)
- **NUMA factor**: 1.5-3.0 typical
- **GPU vs CPU**: 10-100× for suitable workloads
- **Green500 leaders**: 50+ GFLOPS/Watt
- **Warp size** (NVIDIA): 32 threads
- **Max threads per CUDA block**: 1024

### Quick Mnemonics:

- **SISD-SIMD-MISD-MIMD**: "Single Single, Single Multiple, Multiple Single, Multiple Multiple"
- **MESI**: "My Exclusive Shared Items" or "Modified Exclusive Shared Invalid"
- **Amdahl limiting**: "Serial Sequences Severely Strangle Speedup"
- **HPC Applications**: "Weather, Molecules, Fluids, Cosmos, Chemistry, Genes" (W-M-F-C-C-G)
- **Optimization order**: "Algorithm Demolishes Other Concerns" (A-D-O-C)

---

## Probable Hot Topics for Exam

1. **Amdahl's Law numerical problems** (high probability)
2. **Flynn's taxonomy classification** with real examples
3. **Speedup and efficiency calculations**
4. **Cache coherence MESI protocol** states and transitions
5. **OpenMP vs MPI comparison** and when to use each
6. **Interconnection network properties** (especially hypercube)
7. **GPU architecture** and CUDA programming basics
8. **Performance optimization techniques** hierarchy
9. **Exascale computing** and current systems
10. **HPC applications** in scientific computing

### Focus Areas by Chapter:

**Ch 1 (20%)**: Flynn's taxonomy, Amdahl's Law, HPC definition
**Ch 2 (25%)**: Memory architectures (UMA/NUMA), cache coherence, networks
**Ch 3 (25%)**: OpenMP, MPI, CUDA basics, programming model comparison
**Ch 4 (20%)**: Performance metrics, optimization techniques, benchmarking
**Ch 5 (10%)**: Applications overview, current trends (exascale, AI/ML)

---

## Final Tips

1. **Formulas**: Know derivations, not just final formulas
2. **Comparisons**: Make tables for easy recall (UMA vs NUMA, OpenMP vs MPI)
3. **Examples**: Have one concrete example ready for each concept
4. **Numbers**: Memorize key figures (Frontier EFLOPS, cache line size, etc.)
5. **Diagrams**: Be able to sketch architecture diagrams (cache coherence, CUDA hierarchy)
6. **Trade-offs**: Understand pros/cons (not just features)
7. **Trends**: Know latest (exascale achieved, quantum in NISQ era)
8. **Applications**: Match apps to techniques (weather→MPI, AI→GPU)
9. **Units**: Don't confuse GFLOPS vs GB/s, latency vs bandwidth
10. **Practice**: Work through numerical problems multiple times

**Good Luck! 🚀**
