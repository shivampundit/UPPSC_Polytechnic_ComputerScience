# Chapter 07: Concurrency — MCQs

1) A data race occurs when:
- A. Threads access shared data serialized by locks
- B. Two or more threads access shared data without synchronization and at least one write
- C. Threads are single-threaded
- D. Only reads occur
- Answer: B — Unsynchronized concurrent access with a write causes races.

2) Deadlock requires the following conditions (Coffman):
- A. Mutual exclusion, hold-and-wait, no preemption, circular wait
- B. Mutual inclusion, preemption, LIFO, fairness
- C. Round-robin, no waiting, priority
- D. None
- Answer: A — Classic four necessary conditions.

3) Actor model communicates via:
- A. Shared memory locks
- B. Message passing between isolated actors
- C. Signals only
- D. Open files
- Answer: B — Avoids shared mutable state.

4) Async/await best suits:
- A. CPU-bound heavy computation
- B. I/O-bound concurrency with cooperative scheduling
- C. Parsing grammars
- D. Type inference
- Answer: B — Structured asynchronous I/O.

5) A semaphore is used to:
- A. Count available resources and control access
- B. Replace GC
- C. Parse tokens
- D. Implement polymorphism
- Answer: A — Synchronization primitive.

6) Fine-grained locking can:
- A. Reduce contention but increase complexity
- B. Increase contention always
- C. Eliminate deadlocks automatically
- D. Remove memory barriers
- Answer: A — Trade-off between performance and complexity.

7) Lock-free structures rely on:
- A. Garbage collection only
- B. Atomic operations (CAS) and memory ordering
- C. Parsing tables
- D. Dynamic typing
- Answer: B — Avoids locks via atomic primitives.

8) A barrier synchronizes:
- A. Threads arriving at a point before proceeding
- B. Compiler parsing
- C. VM initialization
- D. Garbage collector
- Answer: A — Collective synchronization point.

9) Transactional memory offers:
- A. Atomic blocks with optimistic concurrency
- B. Deterministic scheduling
- C. No overhead
- D. No conflicts
- Answer: A — Transactions commit or abort on conflicts.

10) Memory visibility is ensured by:
- A. Undefined behavior
- B. Happens-before relationships and fences/volatiles
- C. Parsing rules
- D. VM opcodes
- Answer: B — Ordering rules guarantee visibility across threads.
