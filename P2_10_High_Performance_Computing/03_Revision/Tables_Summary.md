# Tables Summary: High Performance Computing

## Comprehensive Comparison Tables for Quick Reference

---

## Table 1: HPC vs Traditional Computing

| Aspect | Traditional Computing | High Performance Computing |
|--------|----------------------|---------------------------|
| **Processors** | 1-64 cores | 100s to 100,000s processors |
| **Memory** | GBs (4-128 GB) | TBs (1-100 TB) |
| **Performance** | GFLOPS (10⁹) | PFLOPS (10¹⁵) to EFLOPS (10¹⁸) |
| **Cost** | $500-$5,000 | $1M-$500M |
| **Power** | 100-500 W | 1-30 MW |
| **Applications** | General purpose | Scientific computing, AI, big data |
| **Programming** | Serial, simple parallel | MPI, OpenMP, CUDA, hybrid |
| **Architecture** | Single node | Cluster, grid, cloud |
| **Scalability** | Limited (1 node) | Excellent (1000s of nodes) |
| **Interconnect** | PCIe | InfiniBand, specialized networks |

---

## Table 2: Flynn's Taxonomy

| Type | Instructions | Data | Description | Examples | Parallelism Level |
|------|-------------|------|-------------|----------|-------------------|
| **SISD** | Single | Single | Sequential von Neumann | Old CPUs, PDP-11 | None |
| **SIMD** | Single | Multiple | Same operation on multiple data | Vector processors, GPUs, AVX | Data-level |
| **MISD** | Multiple | Single | Different operations on same data | Fault-tolerant systems, rare | Instruction-level (rare) |
| **MIMD** | Multiple | Multiple | Independent instruction/data streams | Multicore, clusters, cloud | Task and data-level |

**Key Points:**
- SIMD: Best for data-parallel workloads (matrix operations, image processing)
- MIMD: Most flexible and common in modern HPC
- SPMD (Single Program Multiple Data): MIMD subset, same program with different data

---

## Table 3: Memory Organization Comparison

| Feature | UMA | NUMA | Distributed Memory |
|---------|-----|------|-------------------|
| **Full Name** | Uniform Memory Access | Non-Uniform Memory Access | Message Passing |
| **Address Space** | Shared global | Shared global | Private per process |
| **Access Time** | Uniform (equal for all) | Non-uniform (local fast, remote slow) | Via messages (slowest) |
| **Scalability** | Poor (<32 processors) | Good (100s processors) | Excellent (100,000s processors) |
| **Cache Coherence** | Hardware-managed | Hardware-managed | Not applicable |
| **Communication** | Implicit (memory) | Implicit (memory) | Explicit (MPI) |
| **Programming** | Easier (OpenMP, Pthreads) | Medium (NUMA-aware) | Harder (MPI) |
| **Examples** | Early SMPs, small servers | Multi-socket servers | Clusters, supercomputers |
| **Typical Hardware** | Bus-based SMP | AMD EPYC, Intel Xeon multi-socket | Beowulf clusters, Frontier |
| **NUMA Factor** | 1.0 (uniform) | 1.5-3.0 | N/A |
| **Memory Capacity** | Limited (shared bus) | Moderate (per socket) | Massive (per node) |
| **Best For** | Small parallel tasks | Medium parallelism | Large-scale HPC |

---

## Table 4: Cache Coherence Protocols

### MESI States

| State | Abbreviation | Description | Can Read? | Can Write? | In Memory? |
|-------|--------------|-------------|-----------|-----------|-----------|
| **Modified** | M | Only copy, dirty (modified) | Yes | Yes | No (stale) |
| **Exclusive** | E | Only copy, clean (matches memory) | Yes | Yes | Yes (current) |
| **Shared** | S | Multiple clean copies | Yes | No* | Yes (current) |
| **Invalid** | I | Cache line not valid | No | No | N/A |

*Write to Shared line triggers transition to Modified and invalidates others

### MESI Transitions

| Event | From State | To State | Action |
|-------|-----------|----------|--------|
| Read Miss (no one has it) | I | E | Load from memory, exclusive |
| Read Miss (others have it) | I | S | Load from memory, shared |
| Write Hit | E | M | Modify locally |
| Write Hit | S | M | Invalidate all other copies, modify |
| Write Miss | I | M | Load from memory/cache, modify, invalidate others |
| Writeback | M | S/E | Write to memory, downgrade |
| Read by another | E | S | Share with others |
| Read by another | M | S | Writeback to memory, share |
| Invalidation | S | I | Invalidate (another processor wrote) |

---

## Table 5: Interconnection Network Topologies

### Static Networks (Point-to-Point Links)

| Topology | Nodes (N) | Degree | Diameter | Bisection Width | Links | Best For |
|----------|-----------|--------|----------|-----------------|-------|----------|
| **Linear Array** | N | 2 | N-1 | 1 | N-1 | Simple, poor performance |
| **Ring** | N | 2 | ⌊N/2⌋ | 2 | N | Token-based protocols |
| **2D Mesh** | N | 4* | 2(√N-1) | √N | 2N-2√N | Planar layout, scalable |
| **2D Torus** | N | 4 | √N | 2√N | 2N | Better than mesh |
| **3D Mesh** | N | 6* | 3(∛N-1) | N^(2/3) | 3N-3N^(2/3) | High connectivity |
| **3D Torus** | N | 6 | (3/2)∛N | 2N^(2/3) | 3N | Modern supercomputers |
| **Hypercube** | 2ⁿ | n=log₂N | log₂N | N/2 | (N log₂N)/2 | Excellent but high degree |
| **Binary Tree** | 2ⁿ-1 | 3* | 2log₂(N+1) | 1 | N-1 | Root bottleneck |
| **Fat Tree** | Variable | 3-4 | 2log(N) | High | Variable | High bisection bandwidth |

*Degree varies for edge/leaf nodes

### Dynamic Networks (Switches)

| Topology | Size | Latency | Blocking | Cost (Switches) | Best For |
|----------|------|---------|----------|-----------------|----------|
| **Bus** | N | O(1) | Yes (severe) | 1 | Small (N<10) |
| **Crossbar** | N×M | O(1) | No | N×M crosspoints | Small, expensive |
| **Omega** | N (power of 2) | O(log N) | Yes | (N/2)log₂N | Moderate scalability |
| **Butterfly** | N (power of 2) | O(log N) | Yes | (N log₂N)/2 | Similar to Omega |
| **Clos** | N | O(1) | No (if ≥N middle) | High | Non-blocking, scalable |

### Network Examples in Real Systems

| System | Topology | Notes |
|--------|----------|-------|
| IBM Blue Gene/L | 3D Torus | 65,536 nodes |
| Fujitsu K Computer | 6D Torus | 88,128 nodes |
| Frontier (2022) | Dragonfly | Hierarchical, high-radix |
| Modern Clusters | Fat Tree | InfiniBand, non-blocking |
| GPU (within chip) | Crossbar | Memory controllers to SMs |

---

## Table 6: Multicore (CPU) vs Manycore (GPU)

| Aspect | Multicore CPU | Manycore GPU |
|--------|---------------|--------------|
| **Architecture** | Latency-oriented | Throughput-oriented |
| **Core Count** | 2-128 (typically 8-64) | 1000s-10000s (6000-20000) |
| **Core Complexity** | High (OOO, branch prediction, large caches) | Low (in-order, simple control) |
| **Cache Hierarchy** | Large L1/L2/L3 (MBs per core) | Small L1/L2 (KBs per core) |
| **Memory Bandwidth** | 100-300 GB/s | 1000-3000 GB/s (1-3 TB/s) |
| **Peak FLOPS** | 1-10 TFLOPS | 50-500 TFLOPS |
| **Power Efficiency** | 1-5 GFLOPS/W | 10-50 GFLOPS/W |
| **Programming Model** | OpenMP, Pthreads | CUDA, OpenCL, HIP |
| **Best Workloads** | Irregular, branch-heavy, sequential | Regular, data-parallel, high arithmetic intensity |
| **Thread Switching** | Expensive (μs) | Fast (single cycle) |
| **Control Flow** | Independent per core | SIMT (warp-level lockstep) |
| **Memory Model** | Cache-coherent shared memory | Explicitly managed hierarchy |
| **Context Switches** | Heavyweight | Lightweight (hide latency) |
| **Examples** | Intel Xeon, AMD EPYC | NVIDIA A100/H100, AMD MI300 |
| **Cost** | $500-$10,000 | $10,000-$40,000 |
| **TDP** | 100-400W | 300-700W |
| **Use Cases** | General HPC, databases, simulations | AI/ML training, rendering, molecular dynamics |

---

## Table 7: Programming Models Comparison

| Model | Memory Type | Parallelism | Difficulty | Scalability | Portability | Overhead |
|-------|-------------|-------------|-----------|-------------|-------------|----------|
| **Pthreads** | Shared | Thread-level | Hard | Limited | High (POSIX) | Low |
| **OpenMP** | Shared | Loop/task | Easy | Limited | High | Medium |
| **MPI** | Distributed | Process-level | Medium | Excellent | High (standard) | High (messages) |
| **CUDA** | Device | Data-parallel | Hard | Excellent | Low (NVIDIA only) | Medium |
| **OpenCL** | Device | Data-parallel | Hard | Excellent | High (cross-vendor) | Medium |
| **SYCL** | Device/Host | Data-parallel | Medium | Excellent | High | Medium |
| **OpenACC** | Device | Loop-level | Easy | Good | Medium | Medium |
| **Hybrid (OpenMP+MPI)** | Both | Multi-level | Medium | Excellent | High | Medium |

---

## Table 8: OpenMP Clauses

### Data Sharing Clauses

| Clause | Scope | Description | Initialization | Final Value | Use Case |
|--------|-------|-------------|---------------|-------------|----------|
| **shared(var)** | Shared | All threads access same variable | Original | Last writer | Shared data structures |
| **private(var)** | Private | Each thread has own copy | Undefined | Lost | Temporary variables |
| **firstprivate(var)** | Private | Each thread has own copy | From master | Lost | Loop index, constants |
| **lastprivate(var)** | Private | Each thread has own copy | Undefined | From last iteration | Loop result |
| **reduction(op:var)** | Private | Each thread has own copy, combined at end | Identity element | Reduced value | Sum, product, max, min |
| **default(shared\|none)** | All | Default sharing for variables | - | - | Control default behavior |

### Synchronization Clauses

| Directive | Scope | Description | Performance | Use Case |
|-----------|-------|-------------|-------------|----------|
| **critical** | Named or unnamed | Mutual exclusion (one thread at a time) | Slow (mutex) | Updating shared state |
| **atomic** | Single statement | Atomic memory operation | Fast (hardware) | Simple updates (x++, x+=y) |
| **barrier** | Explicit | Wait for all threads | - | Synchronization point |
| **ordered** | Loop iterations | Execute in serial order | Slow | Order-dependent computations |
| **master** | Single thread | Executed by master thread only | - | I/O, setup/teardown |
| **single** | Single thread | Executed by one thread (not necessarily master) | - | One-time initialization |

### Scheduling Clauses

| Schedule | Chunk Assignment | Overhead | Best For | Load Balancing |
|----------|-----------------|----------|----------|----------------|
| **static** | Compile-time, equal chunks | Lowest | Uniform work | Poor |
| **static,chunk** | Compile-time, specified chunk size | Lowest | Uniform work, cache optimization | Poor |
| **dynamic** | Runtime, on-demand | Medium | Variable work | Good |
| **dynamic,chunk** | Runtime, on-demand with chunk size | Medium | Variable work | Good |
| **guided** | Runtime, large→small chunks | Medium | Variable work | Better |
| **auto** | Compiler/runtime decides | Varies | General | Varies |
| **runtime** | Determined by OMP_SCHEDULE env var | Varies | Testing different schedules | Varies |

---

## Table 9: MPI Operations

### Point-to-Point Communication

| Operation | Type | Completion | Buffer | Use Case |
|-----------|------|------------|--------|----------|
| **MPI_Send** | Blocking | When message sent/buffered | System managed | Simple send |
| **MPI_Recv** | Blocking | When message received | User buffer | Simple receive |
| **MPI_Ssend** | Synchronous blocking | When receiver starts receiving | System managed | Synchronization |
| **MPI_Isend** | Non-blocking | Immediate return | Must persist | Overlap comm/compute |
| **MPI_Irecv** | Non-blocking | Immediate return | Must persist | Overlap comm/compute |
| **MPI_Sendrecv** | Blocking | When both complete | Separate buffers | Avoid deadlock |

### Collective Operations

| Operation | Pattern | Root | Result | Use Case |
|-----------|---------|------|--------|----------|
| **MPI_Bcast** | One-to-all | Yes | All have same data | Broadcast parameters |
| **MPI_Scatter** | One-to-all | Yes | Each has different data | Distribute work |
| **MPI_Gather** | All-to-one | Yes | Root has all data | Collect results |
| **MPI_Allgather** | All-to-all | No | All have all data | Global state |
| **MPI_Reduce** | All-to-one | Yes | Root has reduced result | Sum all partial results |
| **MPI_Allreduce** | All-to-all | No | All have reduced result | Global sum/max |
| **MPI_Reduce_scatter** | All-to-all | No | Each has portion of result | Distributed reduction |
| **MPI_Barrier** | Synchronization | No | All synchronized | Timing, debugging |

### Reduction Operations

| Operation | MPI Constant | Description |
|-----------|-------------|-------------|
| Sum | MPI_SUM | Add all values |
| Product | MPI_PROD | Multiply all values |
| Maximum | MPI_MAX | Find maximum value |
| Minimum | MPI_MIN | Find minimum value |
| Logical AND | MPI_LAND | Logical AND |
| Logical OR | MPI_LOR | Logical OR |
| Bitwise AND | MPI_BAND | Bitwise AND |
| Bitwise OR | MPI_BOR | Bitwise OR |
| Maximum + location | MPI_MAXLOC | Maximum with process ID |
| Minimum + location | MPI_MINLOC | Minimum with process ID |

---

## Table 10: CUDA Memory Hierarchy

| Memory Type | Scope | Lifetime | Size | Latency | Bandwidth | Cached | Access Pattern |
|-------------|-------|----------|------|---------|-----------|--------|---------------|
| **Registers** | Thread | Thread | 65K per SM | ~1 cycle | Highest | No | Automatic (compiler) |
| **Local Memory** | Thread | Thread | Large (DRAM) | ~400 cycles | Low | L1/L2 | Automatic (register spill) |
| **Shared Memory** | Block | Block | 48-164 KB per SM | ~10 cycles | Very high | No | Explicitly managed |
| **L1 Cache** | SM | Persistent | 32-128 KB per SM | ~10 cycles | High | - | Automatic (global/local) |
| **L2 Cache** | Device | Persistent | 1-40 MB | ~100 cycles | Medium | - | Automatic (global/local) |
| **Global Memory** | Device | Allocation | GB scale | ~400 cycles | Medium | L1/L2 | Coalescing important |
| **Constant Memory** | Device | Allocation | 64 KB | ~10 cycles (if cached) | High (broadcast) | Yes | Read-only, uniform access |
| **Texture Memory** | Device | Allocation | Large (DRAM) | ~100 cycles (if cached) | Medium | Yes | Read-only, spatial locality |

### Memory Allocation

| Type | Allocation | Declaration | Access |
|------|-----------|-------------|--------|
| **Global** | `cudaMalloc()` | `__device__` | All threads, host via cudaMemcpy |
| **Constant** | `cudaMemcpyToSymbol()` | `__constant__` | All threads (read-only) |
| **Shared** | Static: `__shared__` | In kernel | Threads in same block |
| **Registers** | Automatic | Local variables | Single thread |
| **Texture** | `cudaBindTexture()` | `texture<>` | All threads (read-only) |

---

## Table 11: Performance Metrics

| Metric | Formula | Ideal Value | Typical Range | Interpretation |
|--------|---------|-------------|---------------|----------------|
| **Speedup** | $S_p = \frac{T_1}{T_p}$ | $p$ | 0.5p to 0.9p | Higher is better |
| **Efficiency** | $E_p = \frac{S_p}{p}$ | 1 (100%) | 60-90% | % of ideal speedup |
| **Cost** | $C_p = p \times T_p$ | $T_1$ | > $T_1$ | Resource × time |
| **Overhead** | $T_o = p \times T_p - T_1$ | 0 | Varies | Extra work due to parallelization |
| **Scalability** | Rate of speedup increase with p | Linear | Sub-linear | Strong vs weak scaling |
| **FLOPS** | Floating operations per second | Higher | 10⁹-10¹⁸ | Computational throughput |
| **Bandwidth** | GB/s transferred | Higher | 100-3000 GB/s | Memory/network throughput |
| **Latency** | Time for single operation | Lower | ns-ms | Response time |

---

## Table 12: Amdahl's Law vs Gustafson's Law

| Aspect | Amdahl's Law | Gustafson's Law |
|--------|-------------|----------------|
| **Formula** | $S_p = \frac{1}{(1-P) + P/p}$ | $S_p = (1-P) + p \times P$ |
| **Maximum Speedup** | $\frac{1}{1-P}$ (limited) | $p$ (linear with p) |
| **Problem Size** | Fixed | Scales with processors |
| **Assumption** | Same problem, more processors | Bigger problem with more processors |
| **Scaling Type** | Strong scaling | Weak scaling |
| **Outlook** | Pessimistic | Optimistic |
| **Serial Fraction Impact** | Severe (limits speedup) | Less severe (grows with p) |
| **Practical Example** | Sorting fixed dataset on 1 vs 100 CPUs | Weather model: more processors = higher resolution |
| **Applicability** | Fixed-size problems | Scalable scientific simulations |
| **Key Insight** | "Serial fraction is the enemy" | "Scale the problem with resources" |

### Example Calculations

**Scenario**: P = 0.9 (90% parallelizable), 10% serial

**Amdahl's Law**:
- p=4: $S_4 = \frac{1}{0.1 + 0.9/4} = 3.08$ (77% efficiency)
- p=100: $S_{100} = \frac{1}{0.1 + 0.9/100} = 9.17$ (9% efficiency)
- Max: $S_{max} = \frac{1}{0.1} = 10$ (cannot exceed 10× no matter how many processors)

**Gustafson's Law**:
- p=4: $S_4 = 0.1 + 4 \times 0.9 = 3.7$ (92% efficiency)
- p=100: $S_{100} = 0.1 + 100 \times 0.9 = 90.1$ (90% efficiency)
- Speedup grows near-linearly with p

---

## Table 13: Benchmarks

| Benchmark | Type | Focus | Problem | Metric | Used By | Realism |
|-----------|------|-------|---------|--------|---------|---------|
| **LINPACK (HPL)** | Kernel | Compute | Dense Ax=b | FLOPS | TOP500 | Low (compute-bound) |
| **HPCG** | Kernel | Memory | Sparse CG | GFLOPS | TOP500 | High (memory-bound) |
| **STREAM** | Memory | Bandwidth | Vector ops | GB/s | Memory analysis | High (memory) |
| **NAS EP** | Kernel | Parallel | Embarrassingly parallel | MFLOPS | NASA | Medium |
| **NAS MG** | Kernel | Comm | Multigrid | MFLOPS | NASA | High (irregular) |
| **NAS CG** | Kernel | Memory | Conjugate gradient | MFLOPS | NASA | High (sparse) |
| **NAS FT** | Kernel | Comm | 3D FFT | MFLOPS | NASA | High (all-to-all) |
| **NAS IS** | Kernel | Memory | Integer sort | MOPS | NASA | High (memory) |
| **SPEC HPC** | Application | Real codes | CFD, weather, etc | Time | Research | Very high |
| **Graph500** | Graph | Irregular | BFS traversal | GTEPS | Graph analytics | High (irregular) |

### Benchmark Characteristics

| Benchmark | Arithmetic Intensity | Communication Pattern | Cache Behavior | % of Peak |
|-----------|---------------------|---------------------|----------------|-----------|
| LINPACK | Very high | Broadcast, dense | Good | 70-90% |
| HPCG | Low | Sparse, local | Poor | 1-10% |
| STREAM | Very low | N/A (memory) | Streaming | N/A |
| NAS EP | Very high | Minimal | Excellent | >90% |
| NAS MG | Medium | 3D stencil | Medium | 20-40% |
| NAS FT | Medium | All-to-all | Medium | 30-50% |
| Graph500 | Very low | Irregular, random | Very poor | <1% |

---

## Table 14: Optimization Techniques

| Technique | Level | Impact | Difficulty | Applicable To | Example |
|-----------|-------|--------|-----------|---------------|---------|
| **Better Algorithm** | Algorithm | Very High | Medium | All | O(n²) → O(n log n) |
| **Data Structure** | Data | High | Medium | All | AoS → SoA for SIMD |
| **Cache Blocking** | Code | High | Medium | Loop-heavy | Matrix multiply tiling |
| **Loop Unrolling** | Code | Medium | Low | Loops | Reduce loop overhead |
| **Loop Fusion** | Code | Medium | Low | Multiple loops | Combine to reduce overhead |
| **Vectorization** | Code | High | Low-Med | Data-parallel | SIMD, AVX instructions |
| **Compiler Flags** | Compiler | Medium | Very Low | All | -O3, -march=native |
| **Memory Alignment** | Memory | Medium | Low | Data structures | Align to cache lines (64B) |
| **NUMA-aware Alloc** | Memory | High | Medium | Multi-socket | Allocate on same socket |
| **False Sharing Elim** | Memory | High | Low | Shared mem parallel | Pad to cache line boundaries |
| **Reduce Comm** | Communication | High | Medium | MPI | Bundle messages |
| **Async Comm** | Communication | Medium | Medium | MPI | MPI_Isend/Irecv |
| **Load Balancing** | Parallel | High | Medium | All parallel | Dynamic scheduling |
| **GPU Coalescing** | Memory | Very High | Medium | CUDA | Adjacent threads → adjacent mem |
| **GPU Shared Mem** | Memory | High | Medium | CUDA | Cache frequently accessed data |
| **Reduce Divergence** | Control | Medium | Medium | CUDA | Minimize if/else in warps |

### Optimization Priority Order

1. **Algorithm** - Choose best complexity
2. **Data Structures** - Cache-friendly layouts
3. **Compiler** - Enable optimizations (-O2, -O3)
4. **Code-level** - Loop transforms, reduce branches
5. **Memory** - Alignment, NUMA awareness
6. **Parallelization** - Add parallelism where beneficial
7. **Fine-tuning** - Profile-guided, hand-tuning

---

## Table 15: HPC Application Domains

| Domain | Representative Apps | Problem Size | Parallelism Type | Main Challenge | HPC Requirements |
|--------|---------------------|-------------|------------------|----------------|------------------|
| **Weather/Climate** | CESM, WRF, ECMWF | PBs of data | Data + task | I/O, ensemble runs | 50-100 PFLOPS |
| **Molecular Dynamics** | GROMACS, LAMMPS | Millions of atoms | Spatial decomposition | Long-range forces | 10-100 PFLOPS |
| **CFD** | OpenFOAM, Fluent | Billion cells | Domain decomposition | Mesh quality, turbulence | 1-50 PFLOPS |
| **Astrophysics** | Gadget, Enzo | Billion particles | N-body, AMR | Load balancing, gravity | 10-100 PFLOPS |
| **Quantum Chemistry** | VASP, Gaussian | 100s-1000s atoms | k-point parallelism | Scaling, I/O | 1-10 PFLOPS |
| **Genomics** | BLAST, BWA | TBs of sequences | Embarrassingly parallel | Data management | High throughput |
| **AI/ML Training** | TensorFlow, PyTorch | Billions of parameters | Data + model parallel | Memory capacity, comm | 100+ PFLOPS, GPUs |
| **FEA/Crash** | LS-DYNA, ANSYS | Million elements | Domain decomposition | Contact, nonlinearity | 1-10 PFLOPS |
| **Seismic** | RTM codes | PBs of data | Spatial parallelism | I/O bandwidth | High I/O |
| **Big Data** | Spark, Hadoop | PBs of data | MapReduce | Data locality | High I/O, storage |
| **Graph Analytics** | GraphX, Pregel | Billion edges | Vertex-centric | Irregular memory | Low (memory-bound) |
| **Finance** | Monte Carlo | Millions of scenarios | Embarrassingly parallel | Latency | Moderate, low latency |

---

## Table 16: Current Trends and Technologies

| Technology | Status | Performance/Capability | Power | Cost | Maturity | Adoption |
|------------|--------|----------------------|-------|------|----------|----------|
| **Exascale** | Deployed (2022) | 1+ EFLOPS | 20-30 MW | $500M+ | Production | Limited (3 systems) |
| **GPU Dominance** | Mainstream | 50-500 TFLOPS | 300-700W | $10K-$40K | Mature | Very high |
| **ARM CPUs** | Growing | 1-10 TFLOPS | 100-300W | Lower than x86 | Maturing | Growing (Fugaku, Grace) |
| **TPUs** | Production | 100+ TFLOPS | 200-450W | N/A (cloud) | Mature | Google cloud |
| **Quantum** | NISQ era | 50-1000 qubits | kW | $10M+ | Early | Research |
| **Neuromorphic** | Research | Low FLOPS, high efficiency | <1W | Unknown | Early | Research |
| **Photonic** | Research | Theoretically very high | Very low | Unknown | Experimental | Research |
| **Cloud HPC** | Mainstream | Varies (elastic) | Varies | Pay-per-use | Mature | High and growing |
| **Edge HPC** | Emerging | 1-10 TFLOPS | 10-50W | $500-$5K | Maturing | Growing (auto, IoT) |
| **Containers** | Mainstream | N/A (software) | N/A | Free | Mature | High |

---

## Table 17: Energy Efficiency

| System Type | FLOPS/Watt | Example | Year | Rank |
|-------------|-----------|---------|------|------|
| **Traditional Server** | 1-5 GFLOPS/W | Typical x86 server | 2015 | - |
| **Modern HPC** | 10-30 GFLOPS/W | Frontier | 2022 | TOP500 #1 |
| **Green500 Leaders** | 50-70 GFLOPS/W | H100-based systems | 2023 | Green500 top |
| **Neuromorphic** | >1000 GFLOPS/W | Intel Loihi 2 | 2023 | Research |
| **Human Brain** | ~10^16 FLOPS/W | Biological | - | Theoretical |

---

## Summary: Most Important Tables for Exam

**Priority 1 (Memorize Completely):**
- Table 2: Flynn's Taxonomy
- Table 3: Memory Organization (UMA/NUMA/Distributed)
- Table 12: Amdahl vs Gustafson
- Table 4: MESI Cache Coherence

**Priority 2 (Know Key Points):**
- Table 5: Network Topologies (especially Hypercube formulas)
- Table 6: Multicore vs Manycore
- Table 7: Programming Models
- Table 11: Performance Metrics

**Priority 3 (General Familiarity):**
- Table 8-10: Programming details (OpenMP, MPI, CUDA)
- Table 13-14: Benchmarks and Optimization
- Table 15-17: Applications and Trends

---

**Quick Review Tip:** Print these tables and review them daily in the last week before the exam!
