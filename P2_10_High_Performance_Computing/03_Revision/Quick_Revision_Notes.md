# Quick Revision Notes: High Performance Computing

## Chapter 1: Introduction to High Performance Computing

### Core Concepts

**What is HPC?**
- Aggregating computational power to achieve performance beyond single workstations
- Measured in FLOPS: GFLOPS (10⁹), TFLOPS (10¹²), PFLOPS (10¹⁵), EFLOPS (10¹⁸)
- Enables solving "grand challenge" problems in science, engineering, AI

**Why HPC?**
- Problems too large: Big data analytics, genome sequencing
- Too slow: Real-time weather prediction, crash simulations
- Too complex: Quantum chemistry, protein folding (AlphaFold)
- Scientific discovery: Climate modeling, astrophysics, drug discovery

**HPC Evolution:**
```
1960s: Mainframes → MFLOPS
1970s: Vector processors (Cray-1) → GFLOPS  
1990s: MPPs, Clusters → TFLOPS
2000s: Commodity clusters → PFLOPS (2008: Roadrunner)
2020s: Exascale → EFLOPS (2022: Frontier 1.194 EFLOPS)
```

### Flynn's Taxonomy (Critical!)

**SISD (Single Instruction Single Data):**
- Traditional sequential computer (von Neumann architecture)
- One instruction stream, one data stream
- Example: Old single-core processors
- No parallelism

**SIMD (Single Instruction Multiple Data):**
- Same operation on multiple data elements simultaneously
- One instruction stream, multiple data streams
- Examples: Vector processors (Cray), GPU SIMT, AVX/SSE instructions
- Data-level parallelism

**MISD (Multiple Instruction Single Data):**
- Multiple different operations on same data
- Rare in practice
- Example: Fault-tolerant systems (redundancy), some signal processing
- Multiple instruction streams, one data stream

**MIMD (Multiple Instruction Multiple Data):**
- Most flexible and common
- Multiple independent instruction and data streams
- Examples: Multicore processors, clusters, cloud computing
- Task-level and data-level parallelism
- Can operate in SPMD mode (same program, different data)

### Parallelism Levels

1. **Bit-Level:** Processor word size (8→16→32→64 bits)
2. **Instruction-Level (ILP):** Pipelining, superscalar, out-of-order execution
3. **Data-Level:** SIMD, vector operations, GPU parallelism
4. **Task-Level:** Multiple threads/processes, MIMD

### Performance Laws

**Amdahl's Law** (Fixed-size problem):
$$S_p = \frac{1}{(1-P) + \frac{P}{p}}$$

- **Key insight**: Serial fraction limits speedup
- Maximum speedup (p→∞): $S_{max} = \frac{1}{1-P}$
- Example: 5% serial (P=0.95) → max speedup = 20×
- **Pessimistic** view: "Parallelization hits a wall"

**Gustafson's Law** (Scaled-size problem):
$$S_p = (1-P) + p \times P$$

- **Key insight**: People use more processors for bigger problems
- Linear speedup possible with scaled problem size
- **Optimistic** view: Weak scaling is realistic
- More applicable to real HPC workloads

**Quick Comparison:**
| Aspect | Amdahl | Gustafson |
|--------|--------|-----------|
| Problem Size | Fixed | Scales with p |
| Speedup Limit | 1/(1-P) | Linear (p) |
| Scaling Type | Strong | Weak |

### TOP500

- **What**: Ranks world's 500 fastest supercomputers
- **How**: LINPACK benchmark (dense linear algebra)
- **Frequency**: Updated twice yearly (June, November)
- **Current #1**: Frontier (Oak Ridge, USA) - 1.194 EFLOPS
- **Metrics**: Rmax (achieved), Rpeak (theoretical), Efficiency = Rmax/Rpeak

### HPC Applications

- **Weather/Climate**: ECMWF, CESM models
- **Molecular Dynamics**: GROMACS, drug design
- **CFD**: Aircraft design, turbulence modeling
- **Astrophysics**: Galaxy formation, gravitational waves (LIGO)
- **AI/ML**: GPT-3 training (10,000 GPUs), deep learning
- **Genomics**: Sequencing, AlphaFold protein structure

### Challenges

- **Power**: Exascale systems use 20-30 MW
- **Scalability**: Amdahl's Law, communication overhead
- **Programming**: Complexity of parallel code, debugging
- **Cost**: $100-500 million for top systems
- **Resilience**: MTBF decreases with component count
- **Memory Wall**: Processor-memory speed gap

---

## Chapter 2: Parallel Architectures

### Memory Organization

**Shared Memory:**
- All processors share single global address space
- Communication via memory reads/writes
- Requires cache coherence

**UMA (Uniform Memory Access):**
- All processors equal distance from memory
- **Bus-based**: Simple but limited bandwidth (contention)
- **Scalability**: Poor (typically <32 processors)
- Example: Early SMPs

**NUMA (Non-Uniform Memory Access):**
- Each processor has local memory (fast) + access to remote (slow)
- **NUMA Factor** = Remote latency / Local latency (typical: 1.5-3.0)
- **Scalability**: Better than UMA (100s of processors)
- **Programming**: NUMA-aware allocation for best performance
- Example: Modern multi-socket servers (AMD EPYC, Intel Xeon)

**Distributed Memory:**
- Private memory per processor/node
- Communication via explicit message passing (MPI)
- **Scalability**: Excellent (1000s to 100,000s processors)
- **Programming**: More complex but necessary for large systems
- Example: Cluster nodes, Frontier supercomputer

**Hybrid (Modern Standard):**
- Shared memory within node (NUMA) + distributed between nodes
- Programming: OpenMP (intra-node) + MPI (inter-node)

### Cache Coherence

**Problem:**
- Multiple processors cache same data
- One writes → others have stale copies
- Need protocol to maintain consistency

**MESI Protocol** (Snooping-based):

**States:**
- **M (Modified)**: Only copy, dirty (not in memory yet)
- **E (Exclusive)**: Only copy, clean (matches memory)
- **S (Shared)**: Multiple clean copies exist
- **I (Invalid)**: Cache line not valid

**Key Transitions:**
- **Read Miss**: Invalid → Exclusive (or Shared if others have it)
- **Write**: Exclusive → Modified, Shared → Modified (invalidate others)
- **Writeback**: Modified → Exclusive (or Shared)

**False Sharing:**
- **Problem**: Unrelated variables in same cache line (64 bytes)
- Writes ping-pong cache line between processors
- **Solution**: Pad structures to cache line boundaries
```c
struct padded {
	int data;
	char pad[64 - sizeof(int)];  // Align to 64-byte boundary
};
```

**Directory-Based Coherence:**
- For scalable systems (doesn't broadcast)
- Directory tracks which caches have each line
- Point-to-point messages for invalidations

### Interconnection Networks

**Static Topologies** (Fixed point-to-point links):

**Mesh (2D):**
- Nodes arranged in grid: $\sqrt{N} \times \sqrt{N}$
- Degree: 4 (except edges)
- Diameter: $D = 2(\sqrt{N} - 1)$
- Bisection Width: $\sqrt{N}$
- Simple, scalable, used in modern systems

**Torus (2D):**
- Mesh with wraparound edges
- Degree: 4 (all nodes)
- Diameter: $D = \sqrt{N}$ (better than mesh)
- Bisection Width: $2\sqrt{N}$
- Used in IBM Blue Gene, Fujitsu K computer

**Hypercube:**
- $N = 2^n$ nodes in n-dimensional cube
- **Degree**: $n = \log_2 N$
- **Diameter**: $n = \log_2 N$ (excellent)
- **Bisection Width**: $N/2$
- High connectivity but high degree
- Example: N=64 → Degree=6, Diameter=6

**Dynamic Topologies** (Switches):

**Bus:**
- Shared communication medium
- Simple, low cost
- **Problem**: Contention, limited bandwidth
- Not scalable beyond ~10 processors

**Crossbar:**
- Full NxM switch matrix
- **Advantage**: Non-blocking, O(1) latency
- **Disadvantage**: O(N²) crosspoints, expensive
- Used for small systems or GPU memory

**Omega Network (Multistage):**
- $\log_2 N$ stages of 2×2 switches
- Switches per stage: $N/2$
- Total switches: $(N/2) \times \log_2 N$
- **Cost**: O(N log N) - good compromise
- **Problem**: Blocking (conflicts possible)

### Processor Architectures

**Multicore (Latency-Oriented):**
- Few powerful cores (2-128)
- Complex: OOO execution, branch prediction, large caches
- Examples: Intel Xeon (up to 60 cores), AMD EPYC (up to 96 cores)
- Best for: Sequential and moderate parallelism

**Manycore / GPU (Throughput-Oriented):**
- 1000s of simple cores (NVIDIA A100: 6912 CUDA cores)
- **SIMT**: Single Instruction Multiple Threads
- Massive parallelism, high memory bandwidth (>1 TB/s)
- Examples: NVIDIA H100, AMD MI300, Intel Ponte Vecchio
- Best for: Data-parallel, high arithmetic intensity

**Comparison:**
| Aspect | Multicore CPU | Manycore GPU |
|--------|---------------|--------------|
| Cores | 2-128 | 1000s |
| Core Type | Complex | Simple |
| Cache | Large (MB) | Small (KB) |
| Control | Latency-oriented | Throughput-oriented |
| Best For | General, sequential | Data-parallel |
| Peak FLOPS | 1-10 TFLOPS | 50-500 TFLOPS |

### HPC Systems

**Cluster:**
- Commodity servers + network (Ethernet, InfiniBand)
- **Beowulf**: Original Linux cluster architecture
- Distributed memory, MPI programming
- **Pros**: Cost-effective, scalable, familiar hardware
- **Cons**: Network can be bottleneck
- Most common HPC architecture today

**Grid Computing:**
- Geographically distributed resources
- Heterogeneous systems, multiple organizations
- Example: CERN LHC Computing Grid
- **Status**: Largely replaced by cloud

**Cloud HPC:**
- On-demand, elastic resources
- Pay-per-use, no upfront capital
- Examples: AWS ParallelCluster, Azure CycleCloud, Google Cloud HPC
- **Pros**: Flexibility, no maintenance, burst capacity
- **Cons**: Cost for sustained use, data transfer, less control

---

## Chapter 3: Parallel Programming Models

### Shared Memory: Pthreads

**POSIX Threads (Low-level):**

**Thread Creation:**
```c
pthread_t thread;
pthread_create(&thread, NULL, function, arg);
pthread_join(thread, NULL);
```

**Synchronization:**
- **Mutex**: `pthread_mutex_lock/unlock` - mutual exclusion
- **Condition Variable**: `pthread_cond_wait/signal` - event-based
- **Barrier**: `pthread_barrier_wait` - synchronize all threads

**Use Cases:**
- Fine-grained control needed
- Complex thread interactions
- Low-level system programming

### Shared Memory: OpenMP

**Directive-Based** (Compiler does the work):

**Basic Parallel Region:**
```c
#pragma omp parallel
{
	// Code runs in parallel
	int tid = omp_get_thread_num();
}
```

**Parallel For Loop:**
```c
#pragma omp parallel for
for (int i = 0; i < N; i++) {
	a[i] = b[i] + c[i];  // Iterations divided among threads
}
```

**Data Sharing Clauses:**
- **shared(var)**: All threads access same variable
- **private(var)**: Each thread has its own copy
- **firstprivate(var)**: private + initialized from master
- **lastprivate(var)**: private + last iteration value copied back
- **reduction(op:var)**: Each thread has private copy, combined at end

**Example:**
```c
int sum = 0;
#pragma omp parallel for reduction(+:sum)
for (int i = 0; i < N; i++) {
	sum += array[i];  // Each thread computes partial sum
}
// sum now contains total
```

**Synchronization:**
- **critical**: `#pragma omp critical` - mutex-like (one thread at a time)
- **atomic**: `#pragma omp atomic` - faster for simple operations
- **barrier**: `#pragma omp barrier` - wait for all threads

**Work Sharing:**
- **for**: Divide loop iterations
- **sections**: Different code blocks to different threads
- **single**: Execute once (by one thread)
- **master**: Execute by master thread only

**Scheduling:**
- **static**: Chunks assigned at compile time (default)
- **dynamic**: Chunks assigned at runtime (good for load imbalance)
- **guided**: Large chunks first, then smaller

### Distributed Memory: MPI

**Message Passing Interface (Standard for Clusters):**

**Initialization:**
```c
MPI_Init(&argc, &argv);
int rank, size;
MPI_Comm_rank(MPI_COMM_WORLD, &rank);  // Process ID
MPI_Comm_size(MPI_COMM_WORLD, &size);  // Total processes
// ... computation ...
MPI_Finalize();
```

**Point-to-Point Communication:**

**Blocking:**
```c
// Send
MPI_Send(buffer, count, MPI_INT, dest, tag, MPI_COMM_WORLD);
// Receive
MPI_Recv(buffer, count, MPI_INT, source, tag, MPI_COMM_WORLD, &status);
```

**Non-blocking** (Overlap communication and computation):
```c
MPI_Request request;
MPI_Isend(buffer, count, MPI_INT, dest, tag, MPI_COMM_WORLD, &request);
// ... do other work ...
MPI_Wait(&request, &status);  // Ensure completion
```

**Collective Operations** (All processes participate):

**MPI_Bcast**: One-to-all (broadcast):
```c
MPI_Bcast(buffer, count, MPI_INT, root, MPI_COMM_WORLD);
// Root sends same data to all
```

**MPI_Reduce**: All-to-one (reduction):
```c
MPI_Reduce(sendbuf, recvbuf, count, MPI_INT, MPI_SUM, root, MPI_COMM_WORLD);
// Combine data from all processes to root using operation (SUM, MAX, MIN, etc.)
```

**MPI_Allreduce**: All-to-all reduction:
```c
MPI_Allreduce(sendbuf, recvbuf, count, MPI_INT, MPI_SUM, MPI_COMM_WORLD);
// Like Reduce but result available to all
```

**MPI_Gather**: All-to-one (collect):
```c
MPI_Gather(sendbuf, sendcount, MPI_INT, recvbuf, recvcount, MPI_INT, root, MPI_COMM_WORLD);
// Root collects data from all
```

**MPI_Scatter**: One-to-all (distribute):
```c
MPI_Scatter(sendbuf, sendcount, MPI_INT, recvbuf, recvcount, MPI_INT, root, MPI_COMM_WORLD);
// Root distributes different data to each process
```

**Key MPI Concepts:**
- **SPMD**: Single Program Multiple Data (same executable, different data)
- **Communicator**: Group of processes (MPI_COMM_WORLD = all)
- **Tag**: Message identifier for matching send/recv
- **Deadlock**: Avoid circular waits (all send, all recv)

### GPU Programming: CUDA

**NVIDIA CUDA (Compute Unified Device Architecture):**

**Thread Hierarchy:**
```
Grid (all threads for kernel)
 └─> Blocks (up to 1024 threads, can synchronize)
	  └─> Warps (32 threads, execute in lockstep)
		   └─> Threads (individual execution unit)
```

**Kernel Definition:**
```cuda
__global__ void vectorAdd(float *a, float *b, float *c, int n) {
	int i = blockIdx.x * blockDim.x + threadIdx.x;
	if (i < n) {
		c[i] = a[i] + b[i];
	}
}
```

**Kernel Launch:**
```cuda
int threadsPerBlock = 256;
int blocksPerGrid = (n + threadsPerBlock - 1) / threadsPerBlock;
vectorAdd<<<blocksPerGrid, threadsPerBlock>>>(d_a, d_b, d_c, n);
```

**Memory Hierarchy:**
- **Global**: Large (~40 GB), slow (~200 cycles), accessible by all
- **Shared**: Small (~48 KB/block), fast (~10 cycles), per-block
- **Registers**: Fastest (~1 cycle), limited (65K per SM), per-thread
- **Constant**: Cached, read-only, fast for broadcast
- **Texture**: Cached, read-only, spatial locality

**Memory Transfer:**
```cuda
cudaMalloc(&d_a, size);
cudaMemcpy(d_a, h_a, size, cudaMemcpyHostToDevice);
// ... kernel launch ...
cudaMemcpy(h_c, d_c, size, cudaMemcpyDeviceToHost);
cudaFree(d_a);
```

**Synchronization:**
- **Within Block**: `__syncthreads()` - barrier for block
- **Across Blocks**: Launch separate kernels (implicit barrier between launches)

**Performance Tips:**
- **Coalescing**: Adjacent threads access adjacent memory
- **Occupancy**: More threads hide latency (aim for >50%)
- **Shared Memory**: Cache frequently accessed data
- **Minimize Divergence**: Avoid if/else within warps

### Hybrid Programming

**OpenMP + MPI** (Standard for Modern Clusters):
```c
MPI_Init_thread(&argc, &argv, MPI_THREAD_FUNNELED, &provided);
// MPI between nodes
#pragma omp parallel for
for (...) {
	// OpenMP within node
}
```

**Advantages:**
- Better resource utilization
- Reduced MPI ranks (less memory overhead)
- Overlapping communication and computation

---

## Chapter 4: Performance Measures and Optimization

### Performance Metrics

**Speedup:**
$$S_p = \frac{T_1}{T_p}$$
- Ideal: $S_p = p$ (linear speedup)
- Super-linear possible due to cache effects

**Efficiency:**
$$E_p = \frac{S_p}{p} = \frac{T_1}{p \times T_p}$$
- Ideal: $E_p = 1$ or 100%
- Typical: 60-90% for well-optimized code

**Cost:**
$$\text{Cost} = p \times T_p$$
- Ideal: Cost = $T_1$ (cost-optimal)

**Scalability:**
- **Strong Scaling**: Fixed problem size, vary processors
  - Speedup vs processors
  - Amdahl's Law applies
  
- **Weak Scaling**: Problem size scales with processors
  - Maintain constant time
  - Gustafson's Law applies

**Karp-Flatt Metric:**
$$e = \frac{\frac{1}{S_p} - \frac{1}{p}}{1 - \frac{1}{p}}$$
- Estimates experimentally determined serial fraction
- Accounts for overhead beyond ideal parallelism

### Benchmarking

**LINPACK (HPL - High Performance LINPACK):**
- Solves dense linear system: $Ax = b$
- Basis for TOP500 rankings
- **Pros**: High FLOPS, good for ranking
- **Cons**: Not representative of most applications
- Efficiency: 70-90% of peak typical

**HPCG (High Performance Conjugate Gradient):**
- Sparse matrix, memory-bound
- More realistic than LINPACK
- **Key**: Tests memory subsystem, not just FLOPS
- Efficiency: 1-10% of peak (shows memory bottleneck)

**NAS Parallel Benchmarks:**
- Suite from NASA
- Kernels: EP (embarrassingly parallel), MG (multigrid), CG (conjugate gradient), FT (FFT), IS (integer sort)
- Applications: BT, SP, LU (computational fluid dynamics)
- Various problem sizes (classes A, B, C, D, E)

### Optimization Techniques

**Hierarchy (Most to Least Impact):**
1. **Algorithm**: Better complexity (O(n²) → O(n log n))
2. **Data Structures**: Cache-friendly layouts
3. **Compiler**: Optimization flags (-O2, -O3, -march=native)
4. **Code-level**: Loop transformations, reducing branches

**Algorithm-Level:**
- Choose best complexity for problem size
- Example: Sorting - Quicksort (average O(n log n)) vs Insertion sort (O(n²))
- Approximate algorithms for acceptable accuracy (Monte Carlo)

**Data Structure:**
- **Array of Structures (AoS)** vs **Structure of Arrays (SoA)**:
```c
// AoS: Poor cache locality for vec operations
struct {float x, y, z;} particles[N];

// SoA: Better for SIMD
struct {float x[N], y[N], z[N];} particles;
```

**Compiler Optimization:**
- `-O2`: Standard optimizations (safe)
- `-O3`: Aggressive (may change behavior)
- `-march=native`: Optimize for current CPU (AVX, AVX-512)
- `-ftree-vectorize`: Explicit vectorization
- `-ffast-math`: Relaxed floating-point (may lose precision)

**Loop Transformations:**

**Loop Unrolling** (Reduce overhead):
```c
// Before
for (i = 0; i < N; i++) a[i] = b[i] + c[i];

// After (unroll 4×)
for (i = 0; i < N; i += 4) {
	a[i]   = b[i]   + c[i];
	a[i+1] = b[i+1] + c[i+1];
	a[i+2] = b[i+2] + c[i+2];
	a[i+3] = b[i+3] + c[i+3];
}
```

**Loop Fusion** (Reduce loop overhead):
```c
// Before
for (i = 0; i < N; i++) a[i] = b[i] + c[i];
for (i = 0; i < N; i++) d[i] = a[i] * 2;

// After
for (i = 0; i < N; i++) {
	a[i] = b[i] + c[i];
	d[i] = a[i] * 2;
}
```

**Loop Interchange** (Better cache locality):
```c
// Before (row-major storage, bad)
for (i = 0; i < N; i++)
	for (j = 0; j < N; j++)
		A[j][i] = ...;

// After (column-major access, good)
for (j = 0; j < N; j++)
	for (i = 0; i < N; i++)
		A[j][i] = ...;
```

**Cache Blocking/Tiling** (Improve reuse):
```c
// Matrix multiply with blocking
for (ii = 0; ii < N; ii += BLOCK)
	for (jj = 0; jj < N; jj += BLOCK)
		for (kk = 0; kk < N; kk += BLOCK)
			for (i = ii; i < min(ii+BLOCK, N); i++)
				for (j = jj; j < min(jj+BLOCK, N); j++)
					for (k = kk; k < min(kk+BLOCK, N); k++)
						C[i][j] += A[i][k] * B[k][j];
// BLOCK chosen to fit in cache (e.g., 32-64)
```

**Memory Optimization:**
- **Alignment**: Align data to cache line boundaries (64 bytes)
- **False Sharing**: Pad structures to avoid cache line contention
- **NUMA**: Allocate memory on same socket as computation
- **Prefetching**: `__builtin_prefetch` (compiler hint)

**Communication Optimization (MPI):**
- **Reduce message count**: Bundle small messages
- **Use collectives**: Optimized by MPI library
- **Overlap communication**: Non-blocking (MPI_Isend/Irecv)
- **Minimize data transfer**: Compute locally when possible

**Load Balancing:**
- **Static**: Fixed assignment (good if work predictable)
- **Dynamic**: Runtime distribution (better for imbalanced work)
- OpenMP: `schedule(dynamic, chunksize)`

**GPU Optimization:**
- **Memory Coalescing**: Adjacent threads → adjacent memory
- **Shared Memory**: Cache frequently accessed data
- **Occupancy**: Balance threads vs registers/shared memory
- **Minimize Divergence**: Avoid branching within warps
- **Streams**: Overlap kernel execution and transfers

---

## Chapter 5: HPC Applications and Emerging Trends

### Scientific Computing Applications

**Weather and Climate:**
- **Models**: CESM, WRF, ECMWF IFS
- **Requirements**: 50-100 PFLOPS, TBs memory, fast I/O
- **Challenges**: Chaotic systems, ensemble runs, data assimilation

**Molecular Dynamics:**
- **Codes**: GROMACS, LAMMPS, NAMD
- **Applications**: Protein folding, drug discovery, materials science
- **AlphaFold**: Deep learning for protein structure (Nobel Prize 2024)

**Computational Fluid Dynamics (CFD):**
- **Codes**: OpenFOAM, Fluent, ANSYS
- **Applications**: Aircraft design, turbulence, combustion
- **Methods**: Finite volume, finite element, lattice Boltzmann

**Astrophysics:**
- **N-body simulations**: Galaxy formation, dark matter
- **LIGO**: Gravitational wave detection (Nobel 2017)
- **Event Horizon Telescope**: Black hole imaging

**Quantum Chemistry:**
- **Codes**: VASP, Gaussian, NWChem
- **Methods**: DFT (Density Functional Theory), ab initio
- **Applications**: Molecular properties, reaction dynamics

**Genomics:**
- **Sequencing**: Next-generation sequencing (NGS), variant calling
- **BLAST**: Sequence alignment (highly parallelizable)
- **AlphaFold**: Protein structure prediction (DeepMind)

### Engineering Applications

**Finite Element Analysis (FEA):**
- Structural mechanics, stress analysis
- Codes: ANSYS, Abaqus, LS-DYNA

**Crash Simulation:**
- Automotive safety testing
- Replace physical prototypes
- LS-DYNA on 1000s of cores

**Seismic Processing:**
- Oil and gas exploration
- Massive 3D/4D datasets
- GPU-accelerated

### AI and Machine Learning

**Deep Learning Training:**
- **GPT-3**: 175B parameters, 10,000 GPUs, $10M training cost
- **Parallelism**: Data (different batches), model (split layers), pipeline (stages)
- **Hardware**: NVIDIA A100/H100, Google TPU v4/v5, AMD MI300

**LLMs (Large Language Models):**
- GPT-4, PaLM, LLaMA require massive compute
- Training: Months on 1000s of GPUs
- Inference: Also compute-intensive at scale

**Computer Vision:**
- Image classification, object detection (YOLO, ResNet)
- Medical imaging (MRI analysis, tumor detection)
- Autonomous vehicles

### Big Data Analytics

**MapReduce/Hadoop:**
- Distributed processing framework
- Map (parallel) → Shuffle → Reduce (combine)
- HDFS: Distributed file system

**Apache Spark:**
- In-memory, faster than Hadoop
- RDDs (Resilient Distributed Datasets)
- Machine learning (MLlib), graph processing (GraphX)

**Graph Analytics:**
- Social networks, fraud detection
- PageRank, shortest paths, community detection
- Challenges: Irregular memory access, poor locality

### Financial Computing

- **Risk Analysis**: Monte Carlo simulations (millions of scenarios)
- **Algorithmic Trading**: Microsecond latency requirements
- **Fraud Detection**: Real-time pattern matching

### Current Trends

**Exascale Computing:**
- **Frontier** (USA, 2022): 1.194 EFLOPS, AMD EPYC + Radeon
- **Aurora** (USA, 2023): 1+ EFLOPS, Intel Xeon + Ponte Vecchio
- **El Capitan** (USA, 2024): 2+ EFLOPS expected
- **Challenges**: Power (20-30 MW), resilience, programming

**Energy Efficiency:**
- **Green500**: FLOPS/Watt rankings (leaders >50 GFLOPS/W)
- Renewable energy for data centers
- Liquid cooling (direct-to-chip)
- ARM processors (energy-efficient)

**AI Accelerators:**
- **Google TPU**: Tensor cores, 8-bit precision
- **Cerebras**: Wafer-scale chip (850,000 cores)
- **Graphcore IPU**: Graph-optimized
- **Groq**: Low-latency inference

**Quantum Computing:**
- **NISQ Era**: Noisy Intermediate-Scale Quantum (50-1000 qubits)
- **Leaders**: IBM (433 qubits), Google Sycamore, IonQ, Rigetti
- **Applications**: Optimization, cryptography, quantum chemistry
- **Hybrid**: Quantum + classical HPC

**Cloud HPC:**
- **AWS**: ParallelCluster, EC2 HPC instances (Hpc7a)
- **Azure**: CycleCloud, HBv4 VMs (InfiniBand)
- **Google Cloud**: Batch, C3 VMs
- **Advantages**: Elasticity, no CapEx, burst capacity
- **Challenges**: Cost for sustained use, data egress fees

**Edge Computing:**
- Processing near data source (IoT, autonomous vehicles)
- Low latency requirements (<10ms)
- NVIDIA Jetson, Intel Movidius for edge AI

**Containers:**
- **Singularity/Apptainer**: HPC-focused (no root, MPI-aware)
- **Docker**: General-purpose (security concerns in HPC)
- **Benefits**: Reproducibility, portability, environment isolation

### Future Directions

- **Zettascale** (1000× Exascale): 2030s target
- **Neuromorphic Computing**: Brain-inspired chips (Intel Loihi)
- **Photonic Computing**: Light-based, ultra-fast
- **DNA Computing**: Massive parallelism, biological
- **Hybrid Architectures**: CPU + GPU + FPGA + Quantum

---

## Quick Tips for Each Chapter

### Chapter 1 Tips:
✓ Memorize Amdahl and Gustafson formulas
✓ Know Flynn's 4 types with examples
✓ Practice speedup calculations
✓ Remember TOP500 uses LINPACK
✓ Current #1: Frontier (1.194 EFLOPS)

### Chapter 2 Tips:
✓ UMA = limited scalability, NUMA = better
✓ MESI states: Modified, Exclusive, Shared, Invalid
✓ False sharing: Pad to 64-byte cache lines
✓ Hypercube: Degree = Diameter = log₂N
✓ Multicore ≠ Manycore (CPU vs GPU)

### Chapter 3 Tips:
✓ OpenMP for shared memory (directives)
✓ MPI for distributed memory (messages)
✓ CUDA for GPUs (kernels, threads)
✓ Know reduction clause (OpenMP) and MPI_Reduce
✓ Hybrid = OpenMP + MPI (modern standard)

### Chapter 4 Tips:
✓ Speedup = T₁/Tₚ, Efficiency = S/p
✓ LINPACK (TOP500) vs HPCG (realistic)
✓ Optimization order: Algorithm > Data > Compiler > Code
✓ Cache blocking improves reuse
✓ Loop unrolling reduces overhead

### Chapter 5 Tips:
✓ Know major HPC applications (weather, MD, CFD, AI)
✓ Exascale achieved in 2022 (Frontier)
✓ GPT-3: 175B params, 10K GPUs, $10M training
✓ Green500: FLOPS/Watt (energy efficiency)
✓ Quantum in NISQ era (50-1000 qubits)

---

## Common Pitfalls to Avoid

1. **Confusing SIMD and MIMD** - SIMD is same instruction, MIMD is different
2. **Forgetting Amdahl's serial fraction** - Even 5% serial limits to 20× speedup
3. **Mixing up UMA and NUMA** - UMA uniform, NUMA has local/remote
4. **Cache line size** - It's 64 bytes, not 32 or 128
5. **Thinking GPU always faster** - Only for data-parallel, high arithmetic intensity
6. **MPI_Bcast vs MPI_Scatter** - Bcast sends same data, Scatter sends different
7. **OpenMP shared by default** - Only in parallel region, loop variables are private
8. **Speedup > p is impossible** - It's possible (super-linear) due to cache effects!
9. **LINPACK reflects real performance** - No, HPCG is more realistic
10. **Exascale is 10^15** - No, that's Petascale. Exascale is 10^18 FLOPS

---

**All the best for your exam!** 🎯
