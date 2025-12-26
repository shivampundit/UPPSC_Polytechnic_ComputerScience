# Chapter 02: Parallel Architectures

## 2.1 Memory Organization in Parallel Systems

### 2.1.1 Overview

Memory organization is a fundamental characteristic that distinguishes parallel computer architectures. The way processors access memory significantly impacts:
- Programming model
- Performance characteristics
- Scalability
- Cost

**Three Main Categories:**
1. **Shared Memory** (Uniform/Non-uniform access)
2. **Distributed Memory** (Message passing)
3. **Hybrid** (Combination of above)

### 2.1.2 Shared Memory Architecture

**Definition**: All processors share a common global address space. Any processor can access any memory location.

**Key Characteristics:**
- **Single address space**: All processors see same memory
- **Implicit communication**: Through shared variables
- **Cache coherence**: Hardware ensures consistency
- **Easier programming**: Familiar sequential model extends naturally

**Architecture Diagram:**
```
┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐
│ CPU0 │  │ CPU1 │  │ CPU2 │  │ CPU3 │
└───┬──┘  └───┬──┘  └───┬──┘  └───┬──┘
    │         │         │         │
    └─────────┴─────────┴─────────┘
              │
         ┌────┴────┐
         │   Bus   │ or Interconnection Network
         └────┬────┘
              │
    ┌─────────┴─────────┐
    │  Shared Memory    │
    └───────────────────┘
```

**Types of Shared Memory:**

#### A. UMA (Uniform Memory Access)

**Characteristics:**
- All processors have equal access time to all memory locations
- Symmetric Multiprocessor (SMP) systems
- Typically bus-based
- Limited scalability (4-64 processors typically)

**Access Time:**
- Uniform latency: Same for all processors
- Example: 100 ns for any memory access from any processor

**Architecture:**
```
┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐
│ CPU 0  │  │ CPU 1  │  │ CPU 2  │  │ CPU 3  │
│ Cache  │  │ Cache  │  │ Cache  │  │ Cache  │
└────┬───┘  └────┬───┘  └────┬───┘  └────┬───┘
     │           │           │           │
     └───────────┴───────────┴───────────┘
                 │
            ┌────┴────┐
            │   BUS   │
            └────┬────┘
                 │
     ┌───────────┴───────────┬───────────┐
     │                       │           │
┌────┴────┐  ┌──────────┐  ┌┴─────┐  ┌─┴────┐
│ Memory  │  │  Memory  │  │Memory│  │Memory│
│ Module0 │  │ Module1  │  │Mod2  │  │Mod3  │
└─────────┘  └──────────┘  └──────┘  └──────┘
```

**Advantages:**
- Simple programming model
- Hardware cache coherence
- Fast communication (memory loads/stores)
- Load balancing easier

**Disadvantages:**
- Limited scalability (bus bandwidth bottleneck)
- Cache coherence overhead
- Memory contention
- Expensive for large systems

**Examples:**
- Workstations with multiple CPUs
- Small servers (2-8 socket systems)
- Intel Xeon dual-socket servers

#### B. NUMA (Non-Uniform Memory Access)

**Characteristics:**
- Each processor has local memory (fast access)
- Can access remote memory (slower access)
- Access time varies by memory location
- Better scalability than UMA

**Access Times:**
- Local memory: 50-100 ns
- Remote memory: 150-300 ns (2-3× slower)
- Ratio varies by distance in interconnect

**Architecture:**
```
┌──────────────┐    ┌──────────────┐
│  CPU 0       │    │  CPU 1       │
│  Cache       │    │  Cache       │
└──────┬───────┘    └──────┬───────┘
       │                   │
┌──────┴───────┐    ┌──────┴───────┐
│ Local Memory │    │ Local Memory │
│    (Node 0)  │    │    (Node 1)  │
└──────┬───────┘    └──────┬───────┘
       │                   │
       └─────────┬─────────┘
                 │
          Interconnect Network
                 │
       ┌─────────┴─────────┐
       │                   │
┌──────┴───────┐    ┌──────┴───────┐
│ Local Memory │    │ Local Memory │
│    (Node 2)  │    │    (Node 3)  │
└──────┬───────┘    └──────┬───────┘
       │                   │
┌──────┴───────┐    ┌──────┴───────┐
│  CPU 2       │    │  CPU 3       │
│  Cache       │    │  Cache       │
└──────────────┘    └──────────────┘
```

**Memory Affinity:**
- NUMA-aware allocation: Placing data near processors that use it
- `numactl` utility for controlling placement
- Performance critical for HPC applications

**NUMA Factor:**
$$\text{NUMA Factor} = \frac{\text{Remote Access Time}}{\text{Local Access Time}}$$

Typical values: 1.5 to 3.0

**Advantages:**
- Better scalability than UMA (hundreds of processors)
- Lower memory contention
- Higher aggregate bandwidth

**Disadvantages:**
- Complex memory placement optimization
- Performance depends on data locality
- NUMA-aware programming needed

**Examples:**
- AMD EPYC multi-socket servers
- Intel Xeon multi-socket servers
- SGI UV systems (historical)

**CC-NUMA (Cache-Coherent NUMA):**
- Hardware maintains cache coherence across nodes
- Directory-based protocols
- Most modern NUMA systems are CC-NUMA

#### C. NORMA (No Remote Memory Access)

**Characteristics:**
- Each processor accesses only local memory
- No hardware support for remote access
- Communication via message passing only
- Distributed memory system

### 2.1.3 Cache Coherence

**Problem Statement:**
Multiple processors have private caches of shared memory. When one processor modifies a shared variable, other processors' caches may have stale copies.

**Example of Coherence Problem:**
```
Initial state: Memory location X = 0
CPU 0 reads X → Cache 0: X = 0
CPU 1 reads X → Cache 1: X = 0
CPU 0 writes X = 5 → Cache 0: X = 5 (not yet in memory)
CPU 1 reads X → Cache 1: X = 0 (STALE!)
```

**Coherence Definition:**
A memory system is coherent if:
1. **Write Propagation**: Write by processor P eventually visible to all other processors
2. **Write Serialization**: All writes to same location seen in same order by all processors

#### A. Snooping-Based Protocols

**Mechanism:**
- All caches monitor (snoop) bus transactions
- Bus broadcast ensures all caches see memory operations
- Scalability limited by bus bandwidth

**Write-Invalidate Protocol:**
- When processor writes, invalidate all other copies
- Most common approach (used by x86, ARM)

**Write-Update Protocol:**
- When processor writes, update all other copies
- Higher bus traffic but faster subsequent reads

**MESI Protocol (Most Common)**

**States:**
- **M (Modified)**: Only copy, dirty (differs from memory)
- **E (Exclusive)**: Only copy, clean (same as memory)
- **S (Shared)**: Multiple copies, all clean
- **I (Invalid)**: Not present or stale

**State Transitions:**
```
Read Miss:
  I → E (if no other copies)
  I → S (if other copies exist)

Write Hit:
  M → M (no change)
  E → M (silent transition)
  S → M (invalidate others)

Write Miss:
  I → M (load and modify, invalidate all)

Other Processor Writes:
  M/E/S → I (invalidation)
```

**MESI State Diagram:**
```
        [Invalid]
           │ │
  Read Miss│ │Write/Other Write
           ↓ │
     [Exclusive]────────→[Modified]
           │ Read Hit       │
  Read Miss│  by Others     │ Write Back
    (others│                │
    exist) ↓                ↓
        [Shared]←───────[Memory]
           │
    Write Hit│
           ↓
      [Modified]
```

**Example MESI Execution:**
```
Operation         CPU0 State    CPU1 State    Memory    Bus Activity
Initial              I            I           X=0       -
CPU0: Read X         E            I           X=0       Read
CPU1: Read X         S            S           X=0       Read (Shared)
CPU0: Write X=5      M            I           X=0       Invalidate
CPU1: Read X         S            S           X=5       Write-back, Read
```

**MOESI Protocol (Enhanced):**
- **O (Owned)**: Shared but dirty state
- Reduces memory write-backs
- Used in AMD processors

**False Sharing Problem:**
```
struct {
    int counter0;  // Used by CPU 0
    int counter1;  // Used by CPU 1
} data;  // Both in same cache line (64 bytes)

CPU 0 writes counter0 → Invalidates CPU 1's cache line
CPU 1 writes counter1 → Invalidates CPU 0's cache line
Ping-pong effect, poor performance!
```

**Solution:**
- Align data structures to cache line boundaries
- Padding between frequently modified variables
```c
struct {
    int counter0;
    char padding[60];  // Fill rest of 64-byte cache line
    int counter1;
    char padding2[60];
} data;
```

#### B. Directory-Based Protocols

**Mechanism:**
- Central directory tracks which caches have copies
- Point-to-point messages (not broadcast)
- Scalable to large systems

**Directory Entry:**
```
┌────────────┬────────┬─────────────────┐
│ Memory Addr│ State  │ Sharers Bit Vec │
├────────────┼────────┼─────────────────┤
│   0x1000   │ Shared │ 1001 (CPU 0,3)  │
│   0x1040   │ Exclus │ 0100 (CPU 2)    │
└────────────┴────────┴─────────────────┘
```

**Advantages:**
- Scales better (no bus bottleneck)
- Used in large NUMA systems

**Disadvantages:**
- Directory storage overhead
- Increased latency for invalidations
- Complex implementation

**Examples:**
- SGI Origin
- AMD HyperTransport coherent fabric
- Intel QuickPath Interconnect (QPI)

### 2.1.4 Distributed Memory Architecture

**Definition**: Each processor has private local memory. No global address space. Communication via explicit message passing.

**Architecture:**
```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   CPU 0     │    │   CPU 1     │    │   CPU 2     │
│   Cache     │    │   Cache     │    │   Cache     │
│   Memory    │    │   Memory    │    │   Memory    │
│   NIC       │    │   NIC       │    │   NIC       │
└──────┬──────┘    └──────┬──────┘    └──────┬──────┘
       │                  │                  │
       └──────────────────┴──────────────────┘
              Interconnection Network
                    (e.g., InfiniBand)
```

**Characteristics:**
- **Private memory**: Each processor accesses only local memory
- **No cache coherence**: No shared memory to keep coherent
- **Explicit communication**: Send/receive messages (MPI)
- **Scalability**: Can scale to millions of processors

**Advantages:**
- Excellent scalability
- No cache coherence overhead
- Lower cost (commodity hardware)
- High aggregate memory bandwidth

**Disadvantages:**
- Complex programming (explicit message passing)
- Communication overhead (network latency)
- Difficult load balancing
- Data distribution challenges

**Examples:**
- Beowulf clusters
- Cray XC series
- IBM Blue Gene
- Cloud HPC clusters

#### MPP (Massively Parallel Processors)

**Definition**: Specialized distributed memory systems with proprietary interconnects.

**Characteristics:**
- Hundreds to thousands of nodes
- Custom high-performance interconnect
- Optimized for scientific computing

**Examples:**
- Cray T3E, XT, XE series
- IBM Blue Gene (Blue Gene/L, /P, /Q)
- Thinking Machines CM-5

**Architecture Features:**
- 3D torus network topologies
- Collective operation hardware support
- Integrated high-speed interconnect

### 2.1.5 Hybrid Architecture

**Definition**: Combination of shared memory nodes connected via distributed memory network.

**Architecture:**
```
Node 0                       Node 1
┌──────────────────┐        ┌──────────────────┐
│ ┌────┐  ┌────┐  │        │ ┌────┐  ┌────┐  │
│ │CPU0│  │CPU1│  │        │ │CPU2│  │CPU3│  │
│ └─┬──┘  └─┬──┘  │        │ └─┬──┘  └─┬──┘  │
│   └───────┘     │        │   └───────┘     │
│  Shared Memory  │        │  Shared Memory  │
│      NIC        │        │      NIC        │
└────────┬────────┘        └────────┬────────┘
         │                          │
         └──────────┬───────────────┘
              Interconnect (InfiniBand)
```

**Programming Models:**
- **Within node**: OpenMP (shared memory)
- **Between nodes**: MPI (message passing)
- **Hybrid**: OpenMP + MPI

**Advantages:**
- Leverages benefits of both models
- Good for hierarchical algorithms
- Efficient resource utilization

**Examples:**
- Most modern clusters (multi-socket, multi-core nodes)
- Summit supercomputer (Oak Ridge)
- Frontera (Texas Advanced Computing Center)

## 2.2 Interconnection Networks

### 2.2.1 Overview

**Purpose**: Connect processors, memory, and I/O devices in parallel systems.

**Key Metrics:**

1. **Diameter (D)**: Maximum distance between any two nodes (hops)
   - Affects latency
   - Lower is better

2. **Bisection Width (BW)**: Minimum number of links to cut to divide network in half
   - Affects bandwidth
   - Higher is better

3. **Degree (d)**: Number of links per node
   - Affects cost and complexity
   - Lower is better for cost

4. **Cost**: Total number of links
   - $\text{Cost} = \frac{N \times d}{2}$ for N nodes

5. **Bisection Bandwidth**: Data rate across bisection
   - $\text{Bisection BW} = \text{Bisection Width} \times \text{Link BW}$

### 2.2.2 Static Networks (Topology Fixed)

#### A. Linear Array

**Structure**: Nodes connected in a line.

```
[0]───[1]───[2]───[3]───[4]───[5]
```

**Properties:**
- **Nodes**: N
- **Degree**: 1 (ends) or 2 (middle)
- **Diameter**: N - 1
- **Bisection Width**: 1
- **Total Links**: N - 1

**Advantages:**
- Simple, low cost
- Easy to implement

**Disadvantages:**
- Poor scalability
- High diameter

**Applications:**
- Pipeline processing
- Rarely used for general HPC

#### B. Ring Network

**Structure**: Nodes connected in circular fashion.

```
    [0]
   ╱   ╲
 [5]    [1]
  │      │
 [4]    [2]
   ╲   ╱
    [3]
```

**Properties:**
- **Nodes**: N
- **Degree**: 2
- **Diameter**: ⌊N/2⌋
- **Bisection Width**: 2
- **Total Links**: N

**Improvements**:
- **Bidirectional ring**: Messages can go both directions (reduces diameter)

**Applications:**
- Token ring networks (historical)
- Some routing algorithms

#### C. 2D Mesh

**Structure**: Nodes arranged in 2D grid with nearest-neighbor connections.

```
[0,0]─[0,1]─[0,2]─[0,3]
  │     │     │     │
[1,0]─[1,1]─[1,2]─[1,3]
  │     │     │     │
[2,0]─[2,1]─[2,2]─[2,3]
```

**Properties (√N × √N mesh):**
- **Nodes**: N
- **Degree**: 2 to 4 (corners, edges, interior)
- **Diameter**: 2(√N - 1)
- **Bisection Width**: √N
- **Total Links**: 2N - 2√N

**Advantages:**
- Matches many problem domains (image processing, PDEs)
- Moderate diameter
- Scalable

**Disadvantages:**
- Variable node degree
- Boundary effects

**Applications:**
- Image processing
- Finite element methods
- Cellular automata

#### D. 2D Torus (Wraparound Mesh)

**Structure**: Mesh with wraparound connections (edges connect to opposite edges).

```
[0,0]─[0,1]─[0,2]─[0,3]─┐
  │     │     │     │   │
[1,0]─[1,1]─[1,2]─[1,3]─┤
  │     │     │     │   │
[2,0]─[2,1]─[2,2]─[2,3]─┤
  └─────┴─────┴─────┴───┘
(Additional wraparound connections)
```

**Properties (√N × √N torus):**
- **Nodes**: N
- **Degree**: 4 (uniform)
- **Diameter**: √N (half of mesh!)
- **Bisection Width**: 2√N (double mesh!)
- **Total Links**: 2N

**Advantages:**
- Regular structure (all nodes equal degree)
- Lower diameter than mesh
- Higher bisection bandwidth
- No boundary effects

**Disadvantages:**
- More complex wiring (long wraparound links)

**Applications:**
- Cray XT series
- IBM Blue Gene/L (3D torus)
- K Computer (6D torus)

#### E. Hypercube

**Structure**: n-dimensional cube. N = 2^n nodes.

**Example: 3D Hypercube (n=3, N=8):**
```
     000────001
     ╱│     ╱│
   010────011 │
    │ 100──│─101
    │╱     │╱
   110────111
```

**Properties (n-dimensional hypercube, N = 2^n):**
- **Nodes**: N = 2^n
- **Degree**: n = log₂N
- **Diameter**: n = log₂N
- **Bisection Width**: N/2
- **Total Links**: (N × log₂N) / 2

**Node Connection Rule:**
Node i connects to nodes that differ by exactly 1 bit in binary representation.
Example: Node 5 (101) connects to 4 (100), 7 (111), 1 (001)

**Advantages:**
- Low diameter O(log N)
- High bisection bandwidth
- Symmetric structure
- Rich connectivity

**Disadvantages:**
- Degree increases with size (log N)
- Number of nodes must be power of 2
- Complex wiring

**Routing:**
- **Dimension-ordered routing**: Correct bits one dimension at a time
- Example: Route from 010 to 111:
  - Step 1: 010 → 110 (change bit 0)
  - Step 2: 110 → 111 (change bit 2)

**Applications:**
- Intel iPSC, nCUBE (historical)
- Connection Machine CM-2
- Influenced many modern networks

#### F. Tree Network

**Structure**: Hierarchical tree structure.

**Binary Tree (k=2):**
```
           [0]
         ╱    ╲
       [1]    [2]
      ╱  ╲   ╱  ╲
    [3] [4] [5] [6]
```

**Properties (binary tree, N nodes):**
- **Degree**: 1 (leaves), 3 (internal)
- **Diameter**: 2 log₂(N+1)
- **Bisection Width**: 1 (major bottleneck!)
- **Total Links**: N - 1

**Problem**: Root becomes bottleneck (all communication passes through root).

**Fat-Tree (Improved):**
- Increase link bandwidth toward root
- Multiple paths to root
- Constant bisection bandwidth

```
        [Root: 4× BW]
         ╱         ╲
    [2× BW]      [2× BW]
     ╱   ╲       ╱   ╲
  [1×]  [1×]  [1×]  [1×]  (Leaves)
```

**Advantages (Fat-Tree):**
- Non-blocking communication
- Scalable bandwidth
- Matches many communication patterns

**Applications:**
- Fat-tree used in InfiniBand clusters
- Data center networks (Clos topology, similar to fat-tree)

### 2.2.3 Dynamic Networks (Reconfigurable)

#### A. Bus Network

**Structure**: All nodes share common communication medium.

```
[CPU0] [CPU1] [CPU2] [CPU3]
  │      │      │      │
  └──────┴──────┴──────┘
        Common Bus
```

**Properties:**
- **Degree**: 1
- **Diameter**: 1 (single hop)
- **Bisection Width**: 1
- **Cost**: Low

**Advantages:**
- Simple, low cost
- Easy to expand

**Disadvantages:**
- **Bandwidth bottleneck**: All share single bus
- **Contention**: Only one transaction at a time
- **Poor scalability**: Typically 4-16 nodes maximum

**Applications:**
- Small SMPs
- Traditional motherboards
- Limited to small systems

#### B. Crossbar Switch

**Structure**: N×M switch allowing any input to connect to any output simultaneously (if no conflicts).

```
Inputs      Crossbar       Outputs
  │         Switch          │
CPU0────┐                ┌────MEM0
CPU1────┼────[Matrix]────┼────MEM1
CPU2────┼─── [N × M] ────┼────MEM2
CPU3────┘                └────MEM3
```

**Properties (N×N crossbar):**
- **Switching Points**: N²
- **Simultaneous Connections**: N (non-conflicting)
- **Latency**: O(1)
- **Cost**: O(N²)

**Advantages:**
- **Non-blocking**: Multiple simultaneous connections
- **Low latency**: Single switch
- **High bandwidth**: N parallel paths

**Disadvantages:**
- **Cost**: Quadratic in N (expensive for large N)
- **Complexity**: N² crosspoints
- **Scalability**: Practical up to ~100 nodes

**Applications:**
- Small shared memory systems
- Network switches
- Routers

**Example: 4×4 Crossbar:**
```
     Out0  Out1  Out2  Out3
In0   ×     ●     ×     ×
In1   ×     ×     ●     ×
In2   ●     ×     ×     ×
In3   ×     ×     ×     ●
(● = connection made)
Simultaneous: In0→Out1, In1→Out2, In2→Out0, In3→Out3
```

#### C. Multistage Interconnection Networks (MINs)

**Purpose**: Balance cost and performance between bus (cheap, non-scalable) and crossbar (expensive, scalable).

**General Structure:**
- Multiple stages of smaller switches
- Cost: O(N log N)
- Latency: O(log N)

**Omega Network (Most Common MIN)**

**Structure (8×8 example):**
```
Stage 0      Stage 1      Stage 2
┌───┐        ┌───┐        ┌───┐
─┤2×2├─┬─────┤2×2├─┬──────┤2×2├─ Out0
─┤   ├─┘  ┌──┤   ├─┘  ┌───┤   ├─ Out1
 └───┘    │  └───┘    │   └───┘
┌───┐    │  ┌───┐    │   ┌───┐
─┤2×2├─┬─┼──┤2×2├─┬──┼───┤2×2├─ Out2
─┤   ├─┘ │  ┤   ├─┘  │   ┤   ├─ Out3
 └───┘   │  └───┘    │   └───┘
         └───┐       │
┌───┐        │  ┌───┐│   ┌───┐
─┤2×2├─┬─────┼──┤2×2├┼───┤2×2├─ Out4
─┤   ├─┘     │  ┤   ├┘   ┤   ├─ Out5
 └───┘       │  └───┘    └───┘
┌───┐        │  ┌───┐    ┌───┐
─┤2×2├─┬─────┘──┤2×2├─┬──┤2×2├─ Out6
─┤   ├─┘        ┤   ├─┘  ┤   ├─ Out7
 └───┘          └───┘    └───┘
```

**Properties (N inputs, N outputs):**
- **Stages**: log₂N
- **Switches per stage**: N/2
- **Total switches**: (N/2) × log₂N
- **Links**: N × log₂N
- **Cost**: O(N log N)

**Routing:**
- Based on destination address bits
- Self-routing: Each switch decides based on specific bit

**Example Route (Input 3 to Output 6 in 8×8):**
```
Source: 011 (binary 3)
Dest:   110 (binary 6)
Stage 0: Use bit 2 (MSB) → 1 → upper output
Stage 1: Use bit 1      → 1 → upper output
Stage 2: Use bit 0 (LSB)→ 0 → lower output
Path determined by destination bits!
```

**Advantages:**
- **Lower cost** than crossbar: O(N log N) vs O(N²)
- **Scalable** to large N
- **Self-routing**: Simple switch logic

**Disadvantages:**
- **Blocking**: Some patterns cause conflicts
- **Higher latency** than crossbar: O(log N) vs O(1)

**Butterfly and Baseline Networks:**
- Similar structure to Omega
- Different interconnection patterns
- Same complexity class

**Beneš Network (Non-blocking MIN):**
- Two back-to-back Omega networks
- 2 log₂N - 1 stages
- Non-blocking (can always route)
- Higher cost but guaranteed connectivity

### 2.2.4 Network Comparison Table

| Topology | Degree | Diameter | Bisection Width | Cost | Scalability | Blocking |
|----------|--------|----------|-----------------|------|-------------|----------|
| **Linear** | 2 | N-1 | 1 | N-1 | Poor | - |
| **Ring** | 2 | N/2 | 2 | N | Poor | - |
| **2D Mesh** | 4 | 2√N | √N | 2N | Good | - |
| **2D Torus** | 4 | √N | 2√N | 2N | Good | - |
| **Hypercube** | log N | log N | N/2 | (N log N)/2 | Very Good | - |
| **Binary Tree** | 3 | 2 log N | 1 | N-1 | Poor | - |
| **Fat-Tree** | varies | 2 log N | N/2 | varies | Excellent | No |
| **Bus** | 1 | 1 | 1 | N | Very Poor | Yes |
| **Crossbar** | 1 | 1 | N | N² | Limited | No |
| **Omega** | 2 | log N | N/2 | (N log N)/2 | Good | Yes |

## 2.3 Multicore and Manycore Processors

### 2.3.1 Multicore Processors

**Definition**: Multiple complete processor cores on a single chip, each capable of executing independent instruction streams.

**Motivation:**
- **Power Wall**: Cannot increase frequency due to power density
- **ILP Wall**: Diminishing returns from instruction-level parallelism
- **Solution**: Multiple slower cores instead of one fast core

**Architecture:**
```
┌────────────────────────────────────┐
│      Multicore Processor Chip      │
│                                    │
│  ┌──────┐  ┌──────┐  ┌──────┐    │
│  │ Core0│  │ Core1│  │ Core2│    │
│  │ L1 D │  │ L1 D │  │ L1 D │    │
│  │ L1 I │  │ L1 I │  │ L1 I │    │
│  └───┬──┘  └───┬──┘  └───┬──┘    │
│      │         │         │        │
│  ┌───┴────┐ ┌─┴────┐ ┌──┴────┐   │
│  │ L2     │ │ L2   │ │ L2    │   │
│  └───┬────┘ └──┬───┘ └───┬───┘   │
│      └─────────┴─────────┘        │
│              │                     │
│         ┌────┴────┐                │
│         │   L3    │ (Shared)      │
│         │  Cache  │                │
│         └────┬────┘                │
│              │                     │
│     ┌────────┴─────────┐          │
│     │  Memory Controller│          │
│     └────────┬──────────┘          │
└──────────────┼─────────────────────┘
               ↓
            Memory (RAM)
```

**Cache Hierarchy:**
- **L1 Cache**: Private to each core (32-64 KB data, 32-64 KB instruction)
  - Latency: ~4 cycles
- **L2 Cache**: Private or shared (256 KB - 1 MB per core)
  - Latency: ~12 cycles
- **L3 Cache**: Shared among all cores (8-64 MB)
  - Latency: ~40 cycles
- **Main Memory**: Shared
  - Latency: ~200 cycles

**Characteristics:**
- **Homogeneous cores**: All cores identical
- **Shared memory**: Cache coherent
- **Symmetric**: Any core can run any task
- **Typical core count**: 2-64 cores per chip

**Examples:**
- **Intel Xeon**: 8-64 cores (Cascade Lake, Ice Lake, Sapphire Rapids)
- **AMD EPYC**: 16-96 cores (Milan, Genoa)
- **IBM POWER9**: 12-24 cores
- **ARM Neoverse**: 64-128 cores (Altra, Graviton3)

**Performance Factors:**
- **Clock speed**: 2-3 GHz typical
- **Memory bandwidth**: Critical for multi-core (100-300 GB/s)
- **Cache capacity**: Affects working set size
- **Interconnect**: On-chip network, mesh or ring

**Programming:**
- OpenMP for shared memory parallelism
- Pthreads
- C++ std::thread
- Automatic parallelization (compilers)

### 2.3.2 Manycore Processors

**Definition**: Processors with very large numbers (hundreds to thousands) of simpler cores optimized for throughput.

**Philosophy:**
- **Multicore**: Few powerful cores (latency-oriented)
- **Manycore**: Many simple cores (throughput-oriented)
- Trade single-thread performance for massive parallelism

**Characteristics:**
- **Core count**: 100s to 1000s
- **Simpler cores**: In-order execution, no branch prediction
- **SIMT execution**: Single Instruction Multiple Thread
- **Optimized for**: Data-parallel workloads
- **Memory**: High-bandwidth, multi-level hierarchy

#### A. Graphics Processing Units (GPUs)

**Architecture:**
```
┌──────────────────────────────────────┐
│           GPU Chip                   │
│                                      │
│  ┌─────────────┐    ┌─────────────┐ │
│  │     SM 0    │    │    SM 1     │ │
│  │  ┌────────┐ │    │  ┌────────┐ │ │
│  │  │ Cores  │ │    │  │ Cores  │ │ │
│  │  │(32-128)│ │    │  │(32-128)│ │ │
│  │  └────────┘ │    │  └────────┘ │ │
│  │  Shared Mem │    │  Shared Mem │ │
│  │  Registers  │    │  Registers  │ │
│  └──────┬──────┘    └──────┬──────┘ │
│         │                  │         │
│  (Many more SMs...)                  │
│         │                  │         │
│    ┌────┴──────────────────┴────┐   │
│    │      L2 Cache (6-40 MB)    │   │
│    └────────────┬────────────────┘   │
│                 │                    │
│    ┌────────────┴────────────────┐   │
│    │   Memory Controllers        │   │
│    └────────────┬────────────────┘   │
└─────────────────┼────────────────────┘
                  ↓
            GPU Memory (HBM/GDDR)
            (16-80 GB, 1-2 TB/s bandwidth)
```

**NVIDIA GPU Terminology:**
- **SM (Streaming Multiprocessor)**: Basic processing unit
  - Contains 32-128 CUDA cores
  - Shared memory (16-164 KB)
  - Register file
- **CUDA Core**: Single scalar processor
- **Warp**: Group of 32 threads executing in lockstep (SIMT)

**Example: NVIDIA A100:**
- **SMs**: 108
- **CUDA cores**: 6912 (64 per SM)
- **Tensor cores**: 432 (for AI)
- **Memory**: 40/80 GB HBM2
- **Memory BW**: 1.6 TB/s
- **Peak Performance**: 19.5 TFLOPS (FP64), 312 TFLOPS (Tensor)

**AMD GPU Terminology:**
- **Compute Unit (CU)**: Similar to SM
- **Stream Processor**: Similar to CUDA core

**Programming Model:**
- **CUDA** (NVIDIA-specific)
- **OpenCL** (cross-platform)
- **HIP** (AMD, CUDA-compatible)
- **Directives**: OpenACC, OpenMP target offload

**Memory Hierarchy:**
1. **Registers**: Fastest, per-thread (255 per thread)
2. **Shared Memory**: Fast, per-block (16-164 KB), explicitly managed
3. **L1 Cache**: Per-SM (128 KB combined with shared mem)
4. **L2 Cache**: Global (6-40 MB)
5. **Global Memory**: Largest (16-80 GB), slowest (400-800 cycles)
6. **Constant Memory**: Read-only, cached (64 KB)
7. **Texture Memory**: Read-only, cached, optimized for 2D locality

**Thread Hierarchy:**
```
Grid (all threads)
  ├─ Block 0
  │   ├─ Warp 0 (32 threads)
  │   ├─ Warp 1 (32 threads)
  │   └─ ...
  ├─ Block 1
  │   └─ ...
  └─ ...
```

**Performance Characteristics:**
- **Peak FLOPS**: 10-300 TFLOPS (depending on precision)
- **Memory Bandwidth**: 1-2 TB/s (much higher than CPUs)
- **Latency Hiding**: Thread switching to hide memory latency
- **Best for**: Highly parallel, regular data access patterns

**GPU vs CPU Comparison:**
- **CPU**: Few strong cores (10-100 GFLOPS), low latency, complex control
- **GPU**: Many weak cores (10-100 TFLOPS), high throughput, simple control
- **GPU advantage**: 10-100× for suitable problems

#### B. Intel Xeon Phi (Knights Landing, Discontinued)

**Architecture:**
- 64-72 cores on single chip
- In-order cores, 4-way SMT (256-288 threads)
- 16 GB high-bandwidth memory (MCDRAM, 400 GB/s)
- AVX-512 vector units (512-bit)

**Key Features:**
- Bootable as standalone CPU (unlike GPUs)
- Shared memory programming (OpenMP, MPI)
- X86 ISA (easier porting from CPUs)

**Discontinued**: Last generation in 2017, replaced by Xe GPUs

### 2.3.3 Multicore vs Manycore Comparison

| Aspect | Multicore (CPU) | Manycore (GPU) |
|--------|-----------------|----------------|
| **Core Count** | 2-128 | 1000s-10000s |
| **Core Complexity** | Complex (OoO, branch pred) | Simple (in-order) |
| **Clock Speed** | 2-4 GHz | 1-2 GHz |
| **Memory BW** | 100-300 GB/s | 1-2 TB/s |
| **Programming** | Easier (threads, OpenMP) | Harder (CUDA, kernels) |
| **Single Thread** | Fast (1-10 GFLOPS) | Slow (0.1-1 GFLOPS) |
| **Throughput** | 100 GFLOPS - 1 TFLOPS | 10-300 TFLOPS |
| **Best For** | Irregular, serial, latency-sensitive | Regular, data-parallel, throughput |
| **Power** | 100-300W | 250-700W |
| **Cost** | $500-$10,000 | $1,000-$30,000 |

## 2.4 Cluster Computing

### 2.4.1 Definition and Overview

**Cluster**: Collection of independent computers (nodes) connected via network, working together as a single system.

**Characteristics:**
- **Commodity hardware**: Standard servers/workstations
- **Network interconnect**: Ethernet or high-speed (InfiniBand)
- **Distributed memory**: Message passing (MPI)
- **Linux-based**: Typically runs Linux OS
- **Cost-effective**: Much cheaper than traditional supercomputers

### 2.4.2 Beowulf Clusters

**Definition**: Cluster built from commodity off-the-shelf (COTS) components.

**Typical Components:**
1. **Compute Nodes**: Standard servers (16-64 cores each)
2. **Head Node**: Management, job submission, development
3. **Interconnect**: Gigabit Ethernet or InfiniBand
4. **Storage**: NFS-shared filesystem or parallel filesystem (Lustre, GPFS)
5. **Software**: Linux, MPI, job scheduler (Slurm, PBS)

**Architecture:**
```
        [Users]
           ↓
    ┌─────────────┐
    │  Head Node  │
    │  (Login)    │
    └──────┬──────┘
           │
    ┌──────┴──────┐
    │   Switch    │
    └──────┬──────┘
           │
    ┌──────┴────────────────────────┐
    │                                │
┌───┴───┐  ┌────────┐  ┌────────┐  │
│Compute│  │Compute │  │Compute │...│
│Node 1 │  │Node 2  │  │Node N  │  │
│16-64  │  │16-64   │  │16-64   │  │
│cores  │  │cores   │  │cores   │  │
└───┬───┘  └───┬────┘  └───┬────┘  │
    │          │            │       │
    └──────────┴────────────┴───────┘
           │
    ┌──────┴──────┐
    │   Storage   │
    │  (NFS/Lustre)│
    └─────────────┘
```

**Software Stack:**
```
┌───────────────────────────────┐
│   Applications (MPI programs) │
├───────────────────────────────┤
│   MPI Library (MPICH, OpenMPI)│
├───────────────────────────────┤
│   Job Scheduler (Slurm, PBS)  │
├───────────────────────────────┤
│   Linux OS (CentOS, Ubuntu)   │
├───────────────────────────────┤
│   Hardware (CPUs, Network)    │
└───────────────────────────────┘
```

**Job Scheduling:**
- **Slurm**: Simple Linux Utility for Resource Management
- **PBS/Torque**: Portable Batch System
- **LSF**: Load Sharing Facility

**User Workflow:**
1. Login to head node
2. Write/compile MPI program
3. Submit job script to scheduler
4. Scheduler allocates nodes and launches MPI processes
5. Results written to shared storage

**Example Job Script (Slurm):**
```bash
#!/bin/bash
#SBATCH --nodes=4
#SBATCH --ntasks-per-node=16
#SBATCH --time=02:00:00
#SBATCH --job-name=myjob

module load mpi/openmpi
mpirun ./my_program input.dat
```

**Advantages:**
- **Low cost**: $500-2000 per node
- **Scalability**: Hundreds to thousands of nodes
- **Flexibility**: Can customize hardware
- **Maintainability**: Standard components, easy to replace

**Disadvantages:**
- **Network**: Ethernet slower than specialized interconnects
- **Management**: Requires system administration
- **Space/Power**: Physical infrastructure needed

**Examples:**
- University research clusters
- Corporate HPC clusters
- Cloud-based HPC (AWS, Azure, GCP clusters)

### 2.4.3 Interconnect Technologies

**1. Gigabit Ethernet**
- **Bandwidth**: 1-100 Gbps
- **Latency**: 10-100 μs
- **Cost**: Low
- **Use**: Budget clusters, data transfer

**2. InfiniBand**
- **Bandwidth**: 25-400 Gbps (HDR)
- **Latency**: 1-5 μs
- **Cost**: Medium-High
- **Use**: HPC clusters, high-performance
- **Features**: RDMA (Remote Direct Memory Access), hardware collectives
- **Topologies**: Fat-tree most common

**3. Intel Omni-Path (Discontinued)**
- **Bandwidth**: 100 Gbps
- **Latency**: ~1 μs
- **Alternative to InfiniBand**

**4. Cray Slingshot**
- **Bandwidth**: 200 Gbps
- **Latency**: Sub-microsecond
- **Used in**: Frontier supercomputer

### 2.4.4 Parallel Filesystems

**Problem**: Single NFS server is bottleneck for hundreds of nodes.

**Solution**: Parallel filesystems that stripe data across multiple servers.

**1. Lustre**
- **Used in**: Most TOP500 systems
- **Architecture**: Metadata servers + Object Storage Servers
- **Performance**: 100s GB/s aggregate
- **Capacity**: Petabytes

**2. GPFS (IBM Spectrum Scale)**
- **Features**: POSIX-compliant, high availability
- **Performance**: Similar to Lustre

**3. BeeGFS (formerly FhGFS)**
- **Open source**: Free
- **Easy deployment**

## 2.5 Grid Computing

### 2.5.1 Overview

**Definition**: Distributed computing across multiple administrative domains, sharing geographically dispersed resources.

**Key Characteristics:**
- **Heterogeneous**: Different hardware, OS, architectures
- **Geographically distributed**: Across cities, countries, continents
- **Multiple organizations**: Resource sharing between institutions
- **Opportunistic**: Use idle compute cycles
- **Loosely coupled**: Independent administrative control

**Grid vs Cluster:**

| Aspect | Cluster | Grid |
|--------|---------|------|
| **Location** | Single site | Multiple sites |
| **Ownership** | Single org | Multiple orgs |
| **Homogeneity** | Homogeneous | Heterogeneous |
| **Latency** | Low (μs) | High (ms) |
| **Administration** | Centralized | Distributed |
| **Trust** | High | Variable |

### 2.5.2 Grid Architecture

**Layers:**
```
┌────────────────────────────────┐
│   Applications                 │
├────────────────────────────────┤
│   Grid Services                │
│   (Job mgmt, data mgmt, etc.)  │
├────────────────────────────────┤
│   Grid Middleware              │
│   (Globus, gLite)              │
├────────────────────────────────┤
│   Resources                    │
│   (Compute, Storage, Sensors)  │
└────────────────────────────────┘
```

**Components:**
1. **Resource Layer**: Actual compute/storage resources
2. **Connectivity Layer**: Network protocols
3. **Resource Layer**: Access to individual resources
4. **Collective Layer**: Resource discovery, scheduling
5. **Application Layer**: User applications

### 2.5.3 Grid Middleware

**Globus Toolkit:**
- De facto standard for grid computing
- **Services**:
  - GRAM: Grid Resource Allocation Manager
  - GridFTP: High-performance data transfer
  - GSI: Grid Security Infrastructure
  - MDS: Monitoring and Discovery Service

**gLite:**
- Lightweight middleware for grid computing
- Used by CERN's Worldwide LHC Computing Grid

### 2.5.4 Grid Applications

**1. High Energy Physics**
- **LHC (Large Hadron Collider)**:
  - Worldwide LHC Computing Grid (WLCG)
  - 170 computing centers in 42 countries
  - Process petabytes of collision data

**2. Bioinformatics**
- Protein structure prediction
- Genomic databases

**3. Virtual Organizations**
- Groups of institutions sharing resources
- Example: OSG (Open Science Grid)

**4. Volunteer Computing**
- SETI@home (Search for Extraterrestrial Intelligence)
- Folding@home (protein folding)
- BOINC (Berkeley Open Infrastructure for Network Computing)

### 2.5.5 Decline of Grid Computing

**Reasons:**
- **Cloud computing** emerged as more flexible alternative
- **Complexity**: Difficult to deploy and manage
- **Performance**: High latency between sites
- **Many applications** better suited for clusters or cloud

**Current Status:**
- Legacy systems in some domains (HEP)
- Largely replaced by cloud HPC

## 2.6 Cloud HPC

### 2.6.1 Overview

**Definition**: On-demand access to HPC resources via cloud providers.

**Advantages:**
- **Elasticity**: Scale up/down as needed
- **Pay-per-use**: No capital investment
- **No maintenance**: Provider manages infrastructure
- **Global access**: From anywhere
- **Diverse instances**: CPUs, GPUs, FPGAs

**Disadvantages:**
- **Cost**: Can be expensive for sustained use
- **Performance**: May not match on-premise for some workloads
- **Data transfer**: Moving large datasets costly
- **Security/Privacy**: Data leaves premises

### 2.6.2 Cloud HPC Offerings

**1. Amazon Web Services (AWS)**
- **ParallelCluster**: Deploy HPC clusters easily
- **Instances**:
  - C6i: Compute-optimized (Intel, 3.5 GHz, up to 128 vCPU)
  - Hpc6a: HPC-optimized (AMD EPYC, 96 cores, EFA network)
  - P4d: GPU (8× NVIDIA A100)
- **Storage**: S3, EFS, FSx for Lustre
- **Networking**: Elastic Fabric Adapter (EFA) for low-latency MPI

**2. Microsoft Azure**
- **CycleCloud**: HPC cluster orchestration
- **Instances**:
  - HBv3: HPC (AMD EPYC, 120 cores, 350 Gbps InfiniBand)
  - NDv4: GPU (8× NVIDIA A100)
- **Storage**: Blob storage, Azure NetApp Files

**3. Google Cloud Platform (GCP)**
- **Instances**:
  - C2: Compute-optimized (Intel, up to 60 vCPU)
  - A2: GPU (up to 16× NVIDIA A100)
- **Storage**: Cloud Storage, Filestore

### 2.6.3 Cloud HPC Use Cases

**1. Burst Computing**
- On-premise cluster for baseline
- Cloud for peak demands

**2. Sporadic Workloads**
- Occasional large simulations
- Don't justify owning cluster

**3. Startups**
- No capital for HPC infrastructure
- Pay only when needed

**4. Testing/Development**
- Prototype on cloud before production

### 2.6.4 Cost Considerations

**Example (AWS c6i.32xlarge):**
- 128 vCPU, 256 GB RAM
- On-demand: $5.44/hour = $130/day = $3,900/month
- Spot instances: ~70% discount (but can be terminated)
- Reserved (1-year): ~40% discount

**Comparison to On-Premise:**
- Breakeven typically 1-3 years
- Cloud cheaper for sporadic use
- On-premise cheaper for sustained 24/7 use

---

## Summary

**Key Concepts:**

1. **Memory Organization**:
   - **Shared Memory**: UMA (uniform access), NUMA (non-uniform access), cache coherence required
   - **Distributed Memory**: Private memory per node, message passing, no coherence
   - **Hybrid**: Shared memory nodes + distributed memory network

2. **Cache Coherence**:
   - **Snooping Protocols**: Bus-based, MESI (Modified, Exclusive, Shared, Invalid)
   - **Directory Protocols**: Scalable, point-to-point messages
   - **False Sharing**: Performance problem when unrelated data shares cache lines

3. **Interconnection Networks**:
   - **Static**: Mesh (diameter 2√N), Torus (diameter √N), Hypercube (diameter log N)
   - **Dynamic**: Bus (limited), Crossbar (non-blocking, O(N²)), Omega (O(N log N))
   - **Metrics**: Diameter, bisection width, degree, cost

4. **Processors**:
   - **Multicore**: 2-128 complex cores, shared memory, OpenMP
   - **Manycore (GPU)**: 1000s simple cores, high throughput, CUDA/OpenCL

5. **Systems**:
   - **Clusters**: Commodity hardware, distributed memory, MPI, cost-effective
   - **Grid**: Geographically distributed, heterogeneous, multiple organizations
   - **Cloud**: On-demand, elastic, pay-per-use, AWS/Azure/GCP

**Important Formulas:**
- Hypercube: Nodes = 2^n, Degree = n, Diameter = n
- Mesh: Diameter = 2(√N - 1), Bisection = √N
- Torus: Diameter = √N, Bisection = 2√N
- NUMA Factor = Remote Access Time / Local Access Time
