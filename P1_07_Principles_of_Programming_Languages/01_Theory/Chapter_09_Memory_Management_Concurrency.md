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

## Exam Tips
- Compare GC strategies with pros/cons
- Give examples of deadlock and prevention techniques
- Explain happens-before with a simple concurrency scenario

## Practice Questions
1. Contrast mark-sweep and copying collectors.
2. Explain generational GC and why it’s effective.
3. Describe the actor model and a typical workflow.
4. Provide a deadlock scenario and a prevention strategy.
5. Explain memory visibility issues and happens-before order.
