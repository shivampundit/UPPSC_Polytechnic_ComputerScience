# Chapter 04: Performance Measures and Optimization

## 4.1 Performance Metrics

### 4.1.1 Execution Time

**Definition**: Time from start to completion of a program.

**Wall-Clock Time** (elapsed time):
- Total time including I/O, OS overhead
- What user experiences
- Measured with timers

**CPU Time**:
- Time CPU actually spends on computation
- Excludes I/O wait, other processes
- Can be > wall-clock time on multicore

**Measurement Tools:**
```c
// C/C++ timing
#include <time.h>
clock_t start = clock();
// ... computation ...
clock_t end = clock();
double cpu_time = ((double)(end - start)) / CLOCKS_PER_SEC;

// MPI timing
double start_time = MPI_Wtime();
// ... computation ...
double end_time = MPI_Wtime();
double elapsed = end_time - start_time;

// OpenMP timing
double start = omp_get_wtime();
// ... computation ...
double end = omp_get_wtime();
double time = end - start;
```

### 4.1.2 Speedup

**Definition**: Ratio of serial execution time to parallel execution time.

**Formula:**
$$S_p = \frac{T_1}{T_p} = \frac{\text{Time on 1 processor}}{\text{Time on p processors}}$$

**Types of Speedup:**

**1. Absolute Speedup:**
- $T_1$ = best sequential algorithm time
- Most rigorous definition

**2. Relative Speedup:**
- $T_1$ = parallel algorithm running on 1 processor
- More common in practice
- May be higher than absolute

**Ideal Speedup**: $S_p = p$ (linear speedup)
- Example: 4 processors → 4× speedup

**Reality**: $S_p < p$ due to:
- Communication overhead
- Load imbalance
- Sequential portions (Amdahl's Law)
- Synchronization

**Super-Linear Speedup**: $S_p > p$
- Rare, but possible
- Causes:
  - **Cache effects**: More processors → more cache → less memory access
  - **Search problems**: Parallel search finds solution faster by pruning

**Example:**
```
Sequential time: 100 seconds
Parallel time (4 processors): 30 seconds
Speedup: S₄ = 100/30 = 3.33×
Efficiency: E₄ = 3.33/4 = 0.83 = 83%
```

### 4.1.3 Efficiency

**Definition**: Speedup per processor, measures utilization.

**Formula:**
$$E_p = \frac{S_p}{p} = \frac{T_1}{p \times T_p}$$

**Range**: 0 to 1 (or 0% to 100%)

**Interpretation:**
- $E_p = 1$: Perfect efficiency (all processors fully utilized)
- $E_p = 0.8$: 80% utilization, 20% wasted
- $E_p < 0.5$: Poor utilization, likely not worth parallelizing

**Factors Reducing Efficiency:**
1. **Communication overhead**: Time spent sending/receiving data
2. **Load imbalance**: Some processors finish early, wait for others
3. **Sequential sections**: Amdahl's Law limitation
4. **Synchronization**: Barriers, locks cause waiting

**Example:**
```
P=1:  T=100s, S=1,    E=1.00 (100%)
P=2:  T=55s,  S=1.82, E=0.91 (91%)
P=4:  T=30s,  S=3.33, E=0.83 (83%)
P=8:  T=18s,  S=5.56, E=0.69 (69%)
P=16: T=12s,  S=8.33, E=0.52 (52%)
```

### 4.1.4 Scalability

**Definition**: Ability to maintain performance as problem size or processor count increases.

**Types:**

**1. Strong Scaling (Fixed-Size Speedup)**
- **Fixed problem size**, increase processors
- Measure: How speedup varies with p
- Goal: Maintain efficiency as p increases
- Limited by Amdahl's Law

**Formula:**
$$S_p = \frac{T_1}{T_p}$$

**Example:** Solve N=1,000,000 element problem on 1, 2, 4, 8, ... processors

**2. Weak Scaling (Fixed-Time Speedup)**
- **Problem size increases proportionally** with processors
- Measure: Keep time constant as both grow
- Goal: Solve p× larger problem in same time with p× processors
- Related to Gustafson's Law

**Formula:**
$$\text{Scaled Speedup} = \frac{T_p \times p}{T_1}$$
Ideally = p (solve p× problem in same time)

**Example:** 
- 1 processor: N=1,000,000 elements
- 4 processors: N=4,000,000 elements
- Check if time remains similar

**Iso-Efficiency Function:**
- Relationship between problem size (W) and processor count (p) to maintain constant efficiency
- $W = f(p)$ where efficiency stays constant
- Smaller f(p) → better scalability

**Scalability Classes:**
```
Perfectly Scalable:     W ∝ p         (linear)
Highly Scalable:        W ∝ p log p
Moderately Scalable:    W ∝ p²
Poorly Scalable:        W ∝ p³ or higher
```

**Scalability Barriers:**
- Communication-to-computation ratio increases
- Memory bandwidth limitations
- Interconnect bandwidth
- Serial bottlenecks

### 4.1.5 Throughput and Latency

**Throughput**: Amount of work completed per unit time
- Measured in: tasks/second, FLOPS, GB/s
- Parallel systems optimize throughput

**Latency**: Time to complete a single task
- Measured in: seconds, microseconds
- Interactive systems optimize latency

**Tradeoff**: Often inversely related
- High throughput may increase individual task latency
- Low latency may reduce overall throughput

### 4.1.6 Cost

**Definition**: Total processor-time product.

**Formula:**
$$\text{Cost} = p \times T_p$$

**Optimal Cost**: Cost = $T_1$ (same as serial)

**Cost-Optimal Algorithm**: Cost within constant factor of $T_1$

**Example:**
```
Sequential:         T₁ = 100s, Cost = 100 processor-seconds
Parallel (4 proc):  T₄ = 30s,  Cost = 4×30 = 120 processor-seconds
Overhead: 20 processor-seconds (20%)
```

## 4.2 Amdahl's Law (Detailed Analysis)

### 4.2.1 Statement and Formula

**Gene Amdahl (1967)**: "The speedup of a parallel program is limited by the time needed for the sequential fraction."

**Formula:**
$$S_p = \frac{1}{(1-P) + \frac{P}{p}}$$

Where:
- $S_p$ = Speedup with p processors
- $P$ = Parallel fraction (0 ≤ P ≤ 1)
- $(1-P)$ = Sequential fraction
- $p$ = Number of processors

**Alternative Forms:**

**Time-based:**
$$T_p = T_1 \times [(1-P) + \frac{P}{p}]$$

**With explicit times:**
$$S_p = \frac{T_{\text{serial}} + T_{\text{parallel}}}{T_{\text{serial}} + \frac{T_{\text{parallel}}}{p}}$$

### 4.2.2 Derivation

**Assumptions:**
1. Fixed problem size (strong scaling)
2. Perfect parallelization of parallel portion (no overhead)
3. Sequential portion cannot be parallelized

**Total Serial Time:**
$$T_1 = T_{\text{seq}} + T_{\text{par}}$$

Normalize: $T_1 = 1$

Let $s = T_{\text{seq}} = 1 - P$ (sequential fraction)

Let $p_f = T_{\text{par}} = P$ (parallel fraction)

**Parallel Time:**
$$T_p = T_{\text{seq}} + \frac{T_{\text{par}}}{p} = (1-P) + \frac{P}{p}$$

**Speedup:**
$$S_p = \frac{T_1}{T_p} = \frac{1}{(1-P) + \frac{P}{p}}$$

### 4.2.3 Maximum Speedup (Asymptotic Limit)

**As p → ∞:**
$$S_{\infty} = \lim_{p \to \infty} \frac{1}{(1-P) + \frac{P}{p}} = \frac{1}{1-P}$$

**Implication**: Maximum speedup is inverse of sequential fraction!

**Examples:**
```
P = 0.50 (50% parallel) → S_max = 1/(1-0.50) = 2×
P = 0.75 (75% parallel) → S_max = 1/(1-0.25) = 4×
P = 0.90 (90% parallel) → S_max = 1/(1-0.10) = 10×
P = 0.95 (95% parallel) → S_max = 1/(1-0.05) = 20×
P = 0.99 (99% parallel) → S_max = 1/(1-0.01) = 100×
```

**Key Insight**: Even 5% sequential code limits speedup to 20×, regardless of number of processors!

### 4.2.4 Graphical Representation

**Speedup vs Processors for different P:**
```
Speedup
   ↑
20 │                                        P=0.95 ----
   │                                    ----
16 │                               -----
   │                         ------       P=0.90
12 │                    -----
   │               -----                  P=0.75
 8 │          -----
   │      ----
 4 │   ---                                P=0.50
   │ --
 0 └───────────────────────────────────────────────→
   0   4   8   12  16  20  24  28  32  Processors
```

**Observations:**
- Diminishing returns as p increases
- Curves flatten (approach asymptote)
- Higher P → better scaling

### 4.2.5 Worked Examples

**Example 1: 90% Parallel**
```
Given: P = 0.9, compute speedup for p = 1, 2, 4, 8, 16, ∞

p=1:   S = 1 / [0.1 + 0.9/1]  = 1 / 1.0   = 1.00×
p=2:   S = 1 / [0.1 + 0.9/2]  = 1 / 0.55  = 1.82×
p=4:   S = 1 / [0.1 + 0.9/4]  = 1 / 0.325 = 3.08×
p=8:   S = 1 / [0.1 + 0.9/8]  = 1 / 0.213 = 4.71×
p=16:  S = 1 / [0.1 + 0.9/16] = 1 / 0.156 = 6.40×
p=∞:   S = 1 / 0.1            = 10.0× (maximum)
```

**Efficiency:**
```
E₂  = 1.82/2  = 0.91 = 91%
E₄  = 3.08/4  = 0.77 = 77%
E₈  = 4.71/8  = 0.59 = 59%
E₁₆ = 6.40/16 = 0.40 = 40%
```

**Example 2: Time-based Calculation**
```
Program: Total time = 200 seconds
Sequential part: 20 seconds (10%)
Parallel part: 180 seconds (90%)
Calculate speedup with 10 processors.

Solution:
T_serial = 20s (unchanged)
T_parallel = 180/10 = 18s
T_total = 20 + 18 = 38s
Speedup = 200/38 = 5.26×

Alternatively using formula:
P = 0.9, p = 10
S₁₀ = 1/[0.1 + 0.9/10] = 1/[0.1 + 0.09] = 1/0.19 = 5.26× ✓
```

**Example 3: Required Parallelism**
```
Question: For speedup of 50× with 64 processors, what parallel fraction needed?

S = 50, p = 64, solve for P:
50 = 1 / [(1-P) + P/64]
(1-P) + P/64 = 1/50 = 0.02
1 - P + P/64 = 0.02
64 - 64P + P = 1.28
64 - 63P = 1.28
63P = 62.72
P = 0.9956

Answer: Need 99.56% parallel fraction!
Even 0.44% sequential limits speedup to 50× with 64 processors.
```

### 4.2.6 Implications for HPC

**1. Optimize the Sequential Part:**
- Reducing sequential fraction has more impact than optimizing parallel part
- Example: Reducing sequential from 10% to 5% doubles max speedup (10× to 20×)

**2. Scalability Limitation:**
- Adding more processors has diminishing returns
- Cost-benefit analysis needed: Is 64→128 processors worth it?

**3. Problem Selection:**
- Some problems inherently sequential (limited P)
- Choose highly parallelizable problems for HPC

**4. Algorithm Design:**
- Design algorithms to maximize P
- Sometimes different algorithm with higher P but more work is better

### 4.2.7 Limitations of Amdahl's Law

**1. Assumes Fixed Problem Size:**
- In practice, larger problems often run with more processors
- See Gustafson's Law for scaled problems

**2. Ignores Overhead:**
- Assumes perfect parallelization (no communication, synchronization cost)
- Real parallel efficiency < Amdahl's prediction

**3. Assumes Constant Sequential Fraction:**
- In reality, may vary with problem size
- Larger problems may have relatively smaller sequential parts

**4. Doesn't Account for Memory:**
- Memory bandwidth can be limiting factor
- Memory per processor may increase with p

## 4.3 Gustafson's Law (Scaled Speedup)

### 4.3.1 Statement and Formula

**John Gustafson (1988)**: "When the problem size increases with the number of processors, speedup grows approximately linearly."

**Formula:**
$$S_p = p - (1-P) \times (p-1) = p + (1-p) \times (1-P)$$

Simplified:
$$S_p = (1-P) + p \times P$$

Where:
- $S_p$ = Scaled speedup
- $p$ = Number of processors
- $P$ = Parallel fraction in parallel execution
- $(1-P)$ = Sequential fraction

**Key Difference from Amdahl:**
- **Amdahl**: Fixed problem size (strong scaling)
- **Gustafson**: Problem size scales with processors (weak scaling)

### 4.3.2 Derivation

**Observation**: In parallel execution, each processor does work for time $T_p$.

**Total Work in Parallel:**
- Sequential part: $(1-P) \times T_p$ (done by one processor)
- Parallel part: $P \times T_p$ (done by all p processors)

**If run sequentially:**
- Sequential part: $(1-P) \times T_p$ (same)
- Parallel part: $P \times T_p \times p$ (all work done by one processor)

**Sequential Time:**
$$T_1 = (1-P) \times T_p + P \times T_p \times p$$
$$T_1 = T_p \times [(1-P) + P \times p]$$

**Speedup:**
$$S_p = \frac{T_1}{T_p} = (1-P) + P \times p$$

### 4.3.3 Comparison with Amdahl

| Aspect | Amdahl's Law | Gustafson's Law |
|--------|--------------|-----------------|
| **Scenario** | Fixed problem size | Scaled problem size |
| **Scaling** | Strong scaling | Weak scaling |
| **Formula** | $S = \frac{1}{(1-P) + P/p}$ | $S = (1-P) + P \times p$ |
| **Max Speedup** | $\frac{1}{1-P}$ (limited) | $p$ (linear) |
| **Pessimistic/Optimistic** | Pessimistic | Optimistic |
| **Use Case** | Fixed constraints | Scalable problems |

**Example Comparison (P=0.9):**
```
Processors  Amdahl's Speedup  Gustafson's Speedup
    1            1.00              1.00
    2            1.82              1.90
    4            3.08              3.70
    8            4.71              7.30
   16            6.40             14.50
   32            7.53             28.90
   64            8.55             57.70
  128            9.19            115.30
   ∞            10.00              ∞
```

**Graphical Comparison:**
```
Speedup
   ↑
128│                                    Gustafson (P=0.9)
   │                                   /
 64│                                  /
   │                                 /
 32│                                /
   │                              /
 16│                             /
   │                           /
  8│                         /   Amdahl (P=0.9)
   │                       / ---
  4│                    /--
   │                 /--
  0└──────────────────────────────────────────────→
   0  16  32  48  64  80  96 112 128  Processors
```

### 4.3.4 Worked Examples

**Example 1: Weak Scaling**
```
Sequential fraction: 5% (1-P = 0.05)
Parallel fraction: 95% (P = 0.95)

p=1:   S = 0.05 + 1×0.95   = 1.00×
p=10:  S = 0.05 + 10×0.95  = 9.55×
p=100: S = 0.05 + 100×0.95 = 95.05×
p=1000:S = 0.05 + 1000×0.95= 950.05×
```

**Example 2: Real Application**
```
Climate model on 1 processor:
- Initialization: 10 seconds (sequential)
- Computation: 990 seconds (parallel)
- Total: 1000 seconds
- P = 990/1000 = 0.99

With 100 processors (scaled problem):
- Initialization: 10 seconds (still sequential)
- Computation: 990 seconds (100× more work, same time)
- Total: 1000 seconds (same time!)

Sequential execution of 100× problem:
- Initialization: 10 seconds
- Computation: 990 × 100 = 99,000 seconds
- Total: 99,010 seconds

Speedup: 99,010 / 1000 = 99.01×

Gustafson formula: S = 0.01 + 100×0.99 = 99.01× ✓
```

### 4.3.5 Applicability

**When Gustafson Applies:**
1. **Scientific simulations**: Higher resolution with more processors
2. **Big data**: Larger datasets as resources increase
3. **Machine learning**: Larger models with more GPUs
4. **Rendering**: Higher quality images with more compute

**When Amdahl Applies:**
1. **Real-time systems**: Fixed deadlines (weather forecasting for tomorrow)
2. **Interactive applications**: Response time critical
3. **Fixed datasets**: Can't scale problem size

**Reality**: Often hybrid
- Scale problem to fit time budget
- Amdahl limits how fast specific problem can be solved
- Gustafson shows how much bigger problem can be tackled

## 4.4 Additional Performance Metrics

### 4.4.1 Karp-Flatt Metric

**Purpose**: Estimate serial fraction from measured speedup.

**Formula:**
$$e = \frac{\frac{1}{S_p} - \frac{1}{p}}{1 - \frac{1}{p}}$$

Where:
- $e$ = Experimentally determined serial fraction
- $S_p$ = Measured speedup
- $p$ = Number of processors

**Ideal**: $e$ should be constant for different $p$. If increases, additional overheads present.

**Example:**
```
Measure: S₄ = 3.2, S₈ = 5.0, S₁₆ = 7.5

e₄  = (1/3.2 - 1/4) / (1 - 1/4)   = (0.3125 - 0.25) / 0.75 = 0.083
e₈  = (1/5.0 - 1/8) / (1 - 1/8)   = (0.2000 - 0.125) / 0.875 = 0.086
e₁₆ = (1/7.5 - 1/16) / (1 - 1/16) = (0.1333 - 0.0625) / 0.9375 = 0.076

Serial fraction ≈ 8%, relatively constant → good scaling
```

### 4.4.2 Iso-Efficiency

**Definition**: Relationship between problem size (W) and processor count (p) needed to maintain constant efficiency.

**Derivation:**
$$E_p = \frac{S_p}{p} = \frac{W}{W + T_o(W,p)}$$

Where $T_o$ is overhead function.

For constant $E_p$:
$$W = C \times T_o(W, p)$$

**Interpretation:**
- How fast must $W$ grow with $p$ to maintain efficiency?
- Smaller growth rate → better scalability

**Scalability Classes:**
```
W = O(p):       Perfectly scalable
W = O(p log p): Highly scalable
W = O(p²):      Moderately scalable
W = O(p³):      Poorly scalable
```

## 4.5 Benchmarking

### 4.5.1 Purpose of Benchmarking

**Goals:**
1. **Compare systems**: Which supercomputer is faster?
2. **Procurement decisions**: Choosing hardware
3. **Performance tracking**: Is new software/hardware better?
4. **Identify bottlenecks**: Where is system slow?

**Challenges:**
- No single benchmark represents all workloads
- Vendors may optimize specifically for benchmarks
- Real applications may behave differently

### 4.5.2 LINPACK (HPL)

**LINPACK**: Solves dense linear system $Ax = b$ using LU decomposition.

**HPL (High-Performance LINPACK):**
- Basis for TOP500 rankings
- Measures peak double-precision floating-point performance

**Characteristics:**
- **Dense matrix operations**: Heavy FLOPS, regular memory access
- **Highly optimized**: Libraries (BLAS, LAPACK)
- **Scalable**: Can use thousands of processors

**Performance Metrics:**
- $R_{\text{max}}$: Maximum achieved performance (FLOPS)
- $R_{\text{peak}}$: Theoretical peak performance
- **Efficiency**: $R_{\text{max}} / R_{\text{peak}}$ (typically 60-90%)

**Limitations:**
- Not representative of all applications
- Doesn't stress memory bandwidth significantly
- Doesn't test irregular algorithms

### 4.5.3 HPCG (High-Performance Conjugate Gradient)

**Purpose**: Complement LINPACK with memory-bandwidth-intensive benchmark.

**Algorithm**: Solves sparse linear system using conjugate gradient method.

**Characteristics:**
- **Sparse matrices**: Irregular memory access
- **Memory-bound**: More realistic for many applications
- **Tests**: Memory bandwidth, network latency

**Typical Results**: Much lower efficiency than LINPACK (1-10% of peak)

**Use**: Better predictor of performance for many scientific applications.

### 4.5.4 NAS Parallel Benchmarks (NPB)

**Developed by**: NASA Advanced Supercomputing Division

**Suite**:
- **EP (Embarrassingly Parallel)**: Random number generation
- **MG (Multi-Grid)**: 3D Poisson equation
- **CG (Conjugate Gradient)**: Sparse linear system
- **FT (Fourier Transform)**: 3D FFT
- **IS (Integer Sort)**: Bucket sort
- **BT, SP, LU**: Computational fluid dynamics kernels

**Classes**: S (small), W (workstation), A, B, C, D (increasing size)

**Advantages:**
- Representative of real applications
- Multiple problem types
- Open source

### 4.5.5 SPEC Benchmarks

**SPEC CPU**: Compute-intensive workloads
- Integer and floating-point tests
- Single-threaded and multi-threaded variants

**SPEC HPC**: HPC applications
- Weather, chemistry, molecular dynamics codes

### 4.5.6 Real Application Benchmarks

**Strategy**: Use actual application codes for benchmarking.

**Examples:**
- GROMACS (molecular dynamics)
- WRF (weather forecasting)
- TensorFlow/PyTorch (deep learning)

**Advantages:**
- Most representative
- Identify real bottlenecks

**Disadvantages:**
- Time-consuming
- May not be portable
- Hard to compare across domains

## 4.6 Profiling and Performance Analysis

### 4.6.1 Purpose of Profiling

**Goals:**
1. **Identify hotspots**: Where is time spent?
2. **Find bottlenecks**: What limits performance?
3. **Guide optimization**: Where to focus effort?
4. **Measure improvement**: Did optimization help?

**Profiling Overhead**: Ideally < 5%, acceptable up to 20%

### 4.6.2 Profiling Tools

**1. gprof (GNU Profiler)**
- **Type**: Sampling profiler for CPU time
- **Usage**:
  ```bash
  gcc -pg program.c -o program
  ./program
  gprof program gmon.out > analysis.txt
  ```
- **Output**: Function call counts, time spent

**2. perf (Linux)**
- **Type**: Hardware counter sampling
- **Usage**:
  ```bash
  perf record ./program
  perf report
  ```
- **Metrics**: CPU cycles, cache misses, branch mispredictions

**3. Intel VTune**
- **Type**: Comprehensive profiler
- **Features**: Hotspot analysis, threading analysis, memory access analysis
- **GUI**: Visual performance data

**4. NVIDIA Nsight**
- **Type**: GPU profiler
- **Features**: Kernel profiling, memory throughput, occupancy analysis

**5. TAU (Tuning and Analysis Utilities)**
- **Type**: Parallel profiler
- **Features**: MPI/OpenMP, trace generation, performance database

**6. PAPI (Performance API)**
- **Type**: Hardware counter library
- **Usage**: Programmatically access CPU performance counters
- **Counters**: FLOPS, cache misses, memory bandwidth

### 4.6.3 Performance Bottleneck Identification

**Common Bottlenecks:**

**1. CPU-Bound:**
- Insufficient compute throughput
- **Indicators**: High CPU utilization, low memory bandwidth
- **Solutions**: Optimize algorithms, use SIMD, GPUs

**2. Memory-Bound:**
- Insufficient memory bandwidth
- **Indicators**: Low FLOPS, high memory access latency
- **Solutions**: Cache optimization, data layout, prefetching

**3. Communication-Bound:**
- Network communication overhead
- **Indicators**: Low CPU utilization during MPI calls
- **Solutions**: Overlap communication/computation, reduce message count

**4. Load Imbalance:**
- Unequal work distribution
- **Indicators**: Some processes finish early, wait at barriers
- **Solutions**: Dynamic load balancing, better partitioning

**5. Synchronization:**
- Excessive locking, barriers
- **Indicators**: Time spent in synchronization primitives
- **Solutions**: Reduce critical sections, use lock-free algorithms

### 4.6.4 Roofline Model

**Purpose**: Visualize performance limits (compute vs memory bound).

**Model:**
- **X-axis**: Arithmetic intensity (FLOPS/byte)
- **Y-axis**: Performance (GFLOPS)
- **Roofline**: Min(Peak FLOPS, Bandwidth × Arithmetic Intensity)

**Regions:**
- **Memory-bound**: Left side, performance limited by bandwidth
- **Compute-bound**: Right side, performance limited by peak FLOPS

**Example:**
```
Peak Performance: 400 GFLOPS
Memory Bandwidth: 100 GB/s

Arithmetic Intensity Threshold: 400/100 = 4 FLOPS/byte

Program with AI = 2 FLOPS/byte:
  Max performance = 100 × 2 = 200 GFLOPS (memory-bound)
  
Program with AI = 8 FLOPS/byte:
  Max performance = 400 GFLOPS (compute-bound)
```

**Optimization Strategy:**
- Memory-bound: Reduce memory accesses, improve locality
- Compute-bound: Optimize computation, use SIMD, GPUs

## 4.7 Optimization Techniques

### 4.7.1 Algorithm Optimization

**Principle**: Better algorithm > microoptimizations

**1. Choose Lower Complexity:**
```
Bubble sort:     O(n²)      → Quick sort: O(n log n)
Matrix multiply: O(n³)      → Strassen:   O(n^2.807)
DFT:             O(n²)      → FFT:        O(n log n)
```

**2. Exploit Problem Structure:**
- Sparse matrices: Use sparse storage, operations
- Symmetry: Compute only half, mirror rest
- Separability: Factor multi-dimensional problems

**3. Approximation:**
- Fast multipole method (O(n) instead of O(n²) for n-body)
- Low-rank approximations
- Reduced precision where acceptable

### 4.7.2 Data Structure Optimization

**1. Cache-Friendly Layouts:**

**Array of Structures (AoS):**
```c
struct Particle {
    float x, y, z;
    float vx, vy, vz;
};
Particle particles[N];
```

**Structure of Arrays (SoA):**
```c
struct Particles {
    float x[N], y[N], z[N];
    float vx[N], vy[N], vz[N];
};
```

**Advantage of SoA**: Better cache utilization when accessing only positions or only velocities.

**2. Data Alignment:**
```c
// Align to cache line (64 bytes)
float* array = aligned_alloc(64, N * sizeof(float));
```

**3. Padding:**
- Avoid false sharing in multi-threaded code
- Align structures to cache line boundaries

### 4.7.3 Compiler Optimizations

**Optimization Levels:**
```bash
gcc -O0  # No optimization (debug)
gcc -O1  # Basic optimization
gcc -O2  # Most optimizations (recommended)
gcc -O3  # Aggressive (may increase code size)
gcc -Ofast  # -O3 + non-standard optimizations
```

**Specific Optimizations:**
```bash
-march=native       # Use CPU-specific instructions (AVX, etc.)
-funroll-loops      # Loop unrolling
-ffast-math         # Faster, less precise math
-flto               # Link-time optimization
```

**Vectorization:**
```bash
gcc -O3 -ftree-vectorize -fopt-info-vec
```

**Example:**
```c
// Auto-vectorizable
for(int i = 0; i < N; i++) {
    c[i] = a[i] + b[i];  // Compiler generates SIMD instructions
}
```

### 4.7.4 Code-Level Optimization

**1. Loop Unrolling:**

**Original:**
```c
for(int i = 0; i < N; i++) {
    sum += array[i];
}
```

**Unrolled (4×):**
```c
for(int i = 0; i < N; i += 4) {
    sum += array[i] + array[i+1] + array[i+2] + array[i+3];
}
// Handle remainder
```

**Benefits**: Reduces loop overhead, enables better pipelining

**2. Loop Fusion:**

**Original:**
```c
for(int i = 0; i < N; i++) a[i] = b[i] + c[i];
for(int i = 0; i < N; i++) d[i] = a[i] * 2;
```

**Fused:**
```c
for(int i = 0; i < N; i++) {
    a[i] = b[i] + c[i];
    d[i] = a[i] * 2;
}
```

**Benefits**: Better cache reuse, fewer loop overheads

**3. Loop Interchange:**

**Original (poor cache):**
```c
for(int j = 0; j < N; j++) {
    for(int i = 0; i < N; i++) {
        C[i][j] = A[i][j] + B[i][j];  // Stride N access
    }
}
```

**Interchanged (good cache):**
```c
for(int i = 0; i < N; i++) {
    for(int j = 0; j < N; j++) {
        C[i][j] = A[i][j] + B[i][j];  // Stride 1 access
    }
}
```

### 4.7.5 Cache Optimization (Blocking/Tiling)

**Problem**: Large matrices don't fit in cache.

**Solution**: Process in blocks (tiles) that fit in cache.

**Matrix Multiplication (Naive):**
```c
for(int i = 0; i < N; i++) {
    for(int j = 0; j < N; j++) {
        for(int k = 0; k < N; k++) {
            C[i][j] += A[i][k] * B[k][j];
        }
    }
}
// Cache misses: O(N³) if matrices don't fit in cache
```

**Blocked (Tiled):**
```c
#define BLOCK 32
for(int ii = 0; ii < N; ii += BLOCK) {
    for(int jj = 0; jj < N; jj += BLOCK) {
        for(int kk = 0; kk < N; kk += BLOCK) {
            // Multiply block
            for(int i = ii; i < min(ii+BLOCK, N); i++) {
                for(int j = jj; j < min(jj+BLOCK, N); j++) {
                    for(int k = kk; k < min(kk+BLOCK, N); k++) {
                        C[i][j] += A[i][k] * B[k][j];
                    }
                }
            }
        }
    }
}
// Cache misses: O(N³/B) where B = block size
```

**Speedup**: 5-10× for large matrices

### 4.7.6 Memory Optimization

**1. Reduce Bandwidth Pressure:**
- Compute instead of load (if cheaper)
- Compress data

**2. NUMA-Aware Allocation:**
```c
// Allocate on local NUMA node
void* ptr = numa_alloc_local(size);
```

**3. Prefetching:**
```c
// Software prefetch
__builtin_prefetch(&array[i+16]);  // Prefetch ahead
```

**4. Avoid False Sharing:**
```c
struct PerThreadData {
    long data;
    char padding[64 - sizeof(long)];  // Pad to cache line
} thread_data[NUM_THREADS];
```

### 4.7.7 Communication Optimization (MPI)

**1. Reduce Message Count:**

**Bad:**
```c
for(int i = 0; i < 1000; i++) {
    MPI_Send(&value, 1, MPI_INT, dest, 0, MPI_COMM_WORLD);
}
```

**Good:**
```c
MPI_Send(array, 1000, MPI_INT, dest, 0, MPI_COMM_WORLD);
```

**2. Overlap Communication and Computation:**
```c
MPI_Isend(send_buf, count, MPI_INT, dest, 0, MPI_COMM_WORLD, &req);
compute_on_interior();  // Do useful work while message in flight
MPI_Wait(&req, &status);
```

**3. Use Collective Operations:**
- Optimized by MPI implementation
- Tree-based algorithms

**4. Non-Blocking Collectives (MPI 3.0+):**
```c
MPI_Iallreduce(&local, &global, 1, MPI_INT, MPI_SUM, MPI_COMM_WORLD, &req);
do_other_work();
MPI_Wait(&req, &status);
```

### 4.7.8 Load Balancing

**Static Partitioning:**
```c
int chunk = N / num_procs;
int start = rank * chunk;
int end = start + chunk;
```

**Dynamic (Master-Worker):**
```c
if(rank == 0) {
    // Master distributes work
    while(work_available) {
        MPI_Recv(&request, 1, MPI_INT, MPI_ANY_SOURCE, TAG_REQUEST, ...);
        MPI_Send(&work_item, 1, MPI_INT, request_source, TAG_WORK, ...);
    }
} else {
    // Workers request work
    while(not_done) {
        MPI_Send(&rank, 1, MPI_INT, 0, TAG_REQUEST, ...);
        MPI_Recv(&work, 1, MPI_INT, 0, TAG_WORK, ...);
        process(work);
    }
}
```

**OpenMP Dynamic Scheduling:**
```c
#pragma omp parallel for schedule(dynamic, chunk_size)
for(int i = 0; i < N; i++) {
    variable_work(i);  // Some iterations take longer
}
```

### 4.7.9 GPU Optimization

**1. Memory Coalescing:**
- Adjacent threads access adjacent memory
- Avoid strided access

**2. Shared Memory Usage:**
- Cache frequently accessed data
- Reduce global memory accesses

**3. Occupancy:**
- Balance threads per block, registers, shared memory
- Higher occupancy → better latency hiding

**4. Minimize Divergence:**
- Avoid if-else where threads take different paths
- Restructure to minimize warp divergence

**5. Streams for Concurrency:**
```c
cudaStream_t stream1, stream2;
cudaStreamCreate(&stream1);
cudaStreamCreate(&stream2);

kernel1<<<grid, block, 0, stream1>>>(args1);
kernel2<<<grid, block, 0, stream2>>>(args2);  // Concurrent execution
```

---

## Summary

**Key Performance Metrics:**
1. **Speedup**: $S_p = T_1 / T_p$ (ideal = p)
2. **Efficiency**: $E_p = S_p / p$ (ideal = 1)
3. **Scalability**: Strong (fixed size) vs Weak (scaled size)

**Performance Laws:**
1. **Amdahl's Law**: $S = \frac{1}{(1-P) + P/p}$ → Max speedup = $\frac{1}{1-P}$
2. **Gustafson's Law**: $S = (1-P) + p \times P$ → Linear scaling possible

**Benchmarks:**
- **LINPACK**: Dense linear algebra, FLOPS-oriented
- **HPCG**: Sparse, memory-bound
- **NAS**: Application kernels

**Optimization Strategy:**
1. **Profile** to find hotspots
2. **Algorithm** optimization first (biggest impact)
3. **Data structures** for cache efficiency
4. **Compiler** optimization flags
5. **Code-level**: Blocking, unrolling, fusion
6. **Communication**: Reduce count, overlap with compute
7. **Load balance**: Static or dynamic

**Roofline Model**: Identifies compute-bound vs memory-bound regions

**Tools**: gprof, perf, VTune, Nsight, TAU, PAPI
