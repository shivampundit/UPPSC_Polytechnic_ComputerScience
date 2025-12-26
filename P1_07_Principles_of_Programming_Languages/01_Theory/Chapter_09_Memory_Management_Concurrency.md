# Chapter 09: Memory Management & Concurrency

## Objectives
- Understand memory models, allocation, and garbage collection
- Learn common GC algorithms: mark-sweep, copying, generational
- Study concurrency models: threads, message passing, async/await

## Theory
### Memory Management
- Manual Allocation: malloc/free, new/delete; risks: leaks, dangling pointers
- Automatic GC: pauses vs throughput vs latency; safepoints
- GC Algorithms:
  - Mark-Sweep: trace reachable objects; sweep unreferenced
  - Copying: from-space/to-space; fast allocation, compacting
  - Generational: nursery vs tenured; write barriers, promotion
  - Reference Counting: simple but cycles require assistance

### Concurrency Models
- Shared-Memory Threads: locks, mutexes, condition variables; data races
- Message Passing: actors, channels (CSP); avoid shared state
- Async/Await: cooperative concurrency for I/O-bound tasks
- Transactional Memory: atomic blocks; optimistic concurrency

### Safety & Patterns
- Immutability reduces synchronization needs
- Lock granularity, deadlock prevention (order, timeout), lock-free structures
- Memory consistency: happens-before, volatile, fences

## Key Terms
- GC, Mark-sweep, Generational, Write barrier
- Actors, CSP, Async/await, Transactional memory
- Data race, Deadlock, Memory consistency

## Quick Revision
- GC trade-offs: pause vs throughput vs fragmentation
- Actors communicate via messages; threads share memory
- Async/await simplifies I/O concurrency in many languages

## Advanced Topics

### Garbage Collection Deep Dive
- **Tracing collectors**:
  - **Mark-Sweep**: Mark reachable, sweep dead; fragmentation; no move
  - **Mark-Compact**: Mark + relocate to eliminate fragmentation; expensive
  - **Copying (Cheney)**: Two semispaces; fast allocation (bump pointer); wastes half memory
  - **Generational**: Nursery (young) + tenured (old); most objects die young
    - Minor GC: collect nursery (frequent, fast)
    - Major GC: full heap (rare, slow)
    - Write barriers: track old→young pointers (card marking, remembered sets)
- **Reference counting**: Immediate reclamation; cycle collector needed; overhead on pointer updates
- **Concurrent/Incremental GC**: interleave with mutator; tri-color marking (white/gray/black); read/write barriers
- **Real-time GC**: bounded pause times (Metronome, Azul C4)

### Memory Models & Consistency
- **Sequential consistency (SC)**: global interleaving; intuitive but restrictive
- **Relaxed models (TSO, PSO, ARM, POWER)**: allow reorderings for performance
- **Happens-before**: established by synchronization (locks, volatiles, fences); transitive
- **Data-race freedom**: properly synchronized programs behave sequentially consistent
- **Memory barriers/fences**: enforce ordering; LoadLoad, LoadStore, StoreStore, StoreLoad

### Concurrency Models
- **Shared-memory threads**: mutexes, condition variables, semaphores, monitors
- **Message passing**:
  - **CSP (Communicating Sequential Processes)**: channels (Go); synchronous or buffered
  - **Actor model (Erlang, Akka)**: asynchronous messages; mailboxes; supervision trees
- **Async/await (JavaScript, Python, Rust, C#)**: single-threaded event loop or thread pool; cooperative scheduling
- **Software Transactional Memory (STM)**: atomic blocks; optimistic concurrency; composable
- **Data parallelism**: SIMD, GPU kernels; map-reduce

### Lock-Free & Wait-Free Algorithms
- **Lock-free**: some thread always makes progress (CAS loops)
- **Wait-free**: every thread makes progress in finite steps (rare, complex)
- **ABA problem**: value changes A→B→A unnoticed; use version tags or hazard pointers
- **Atomic operations**: compare-and-swap (CAS), fetch-and-add, load-link/store-conditional

### Deadlock & Livelock
- **Deadlock conditions (Coffman)**: mutual exclusion, hold-and-wait, no preemption, circular wait
- **Prevention**: break one condition (e.g., resource ordering, timeout, deadlock detection)
- **Livelock**: threads active but no progress (e.g., yielding in response to each other)
- **Priority inversion**: low-priority thread holds lock needed by high-priority; priority inheritance mitigates

### Advanced Patterns
- **Read-Copy-Update (RCU)**: readers proceed without locks; writers copy-modify-update pointer
- **Epoch-based reclamation**: defer deallocation until readers finish; used in lock-free structures
- **Work-stealing schedulers**: idle threads steal tasks from busy ones; Cilk, Go, Java ForkJoinPool
- **SPSC/MPSC/MPMC queues**: Single/Multi Producer/Consumer; specialized lock-free implementations

### Ownership & Borrowing (Rust)
- **Ownership**: each value has one owner; automatic drop when owner out of scope
- **Borrowing**: shared (&T) xor mutable (&mut T); enforced at compile time
- **Lifetimes**: annotations ensure references valid; borrow checker prevents dangling pointers
- **Send/Sync traits**: marker traits for thread safety; compiler enforced
