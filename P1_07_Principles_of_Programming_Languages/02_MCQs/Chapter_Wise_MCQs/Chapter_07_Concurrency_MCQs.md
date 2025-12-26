# Chapter 07: Concurrency — MCQs

**Q1.** A data race occurs when:
A. Threads access shared data serialized by locks  
B. Two or more threads access shared data without synchronization and at least one write  
C. Threads are single-threaded  
D. Only reads occur

Correct Answer: B  
Explanation: Unsynchronized concurrent access with a write causes races.

**Q2.** Deadlock requires the following conditions (Coffman):
A. Mutual exclusion, hold-and-wait, no preemption, circular wait  
B. Mutual inclusion, preemption, LIFO, fairness  
C. Round-robin, no waiting, priority  
D. None

Correct Answer: A  
Explanation: Classic four necessary conditions.

**Q3.** Actor model communicates via:
A. Shared memory locks  
B. Message passing between isolated actors  
C. Signals only  
D. Open files

Correct Answer: B  
Explanation: Avoids shared mutable state.

**Q4.** Async/await best suits:
A. CPU-bound heavy computation  
B. I/O-bound concurrency with cooperative scheduling  
C. Parsing grammars  
D. Type inference

Correct Answer: B  
Explanation: Structured asynchronous I/O.

**Q5.** A semaphore is used to:
A. Count available resources and control access  
B. Replace GC  
C. Parse tokens  
D. Implement polymorphism

Correct Answer: A  
Explanation: Synchronization primitive.

**Q6.** Fine-grained locking can:
A. Reduce contention but increase complexity  
B. Increase contention always  
C. Eliminate deadlocks automatically  
D. Remove memory barriers

Correct Answer: A  
Explanation: Trade-off between performance and complexity.

**Q7.** Lock-free structures rely on:
A. Garbage collection only  
B. Atomic operations (CAS) and memory ordering  
C. Parsing tables  
D. Dynamic typing

Correct Answer: B  
Explanation: Avoids locks via atomic primitives.

**Q8.** A barrier synchronizes:
A. Threads arriving at a point before proceeding  
B. Compiler parsing  
C. VM initialization  
D. Garbage collector

Correct Answer: A  
Explanation: Collective synchronization point.

**Q9.** Transactional memory offers:
A. Atomic blocks with optimistic concurrency  
B. Deterministic scheduling  
C. No overhead  
D. No conflicts

Correct Answer: A  
Explanation: Transactions commit or abort on conflicts.

**Q10.** Memory visibility is ensured by:
A. Undefined behavior  
B. Happens-before relationships and fences/volatiles  
C. Parsing rules  
D. VM opcodes

Correct Answer: B  
Explanation: Ordering rules guarantee visibility across threads.

**Q11.** ABA problem in CAS arises when:
A. A value changes from A→B→A unnoticed  
B. CAS is atomic  
C. Locks are used  
D. GC runs

Correct Answer: A  
Explanation: Version tags or hazard pointers mitigate ABA.

**Q12.** Memory models define:
A. Parser behavior  
B. Legal re-orderings and visibility of reads/writes  
C. Type erasure  
D. SSA construction

Correct Answer: B  
Explanation: Ensure reasoning about concurrency.

**Q13.** Happens-before established by:
A. Data races  
B. Synchronization actions (locks, atomics)  
C. Parsing  
D. Exceptions only

Correct Answer: B  
Explanation: Synchronization orders operations.

**Q14.** Futures/promises represent:
A. Threads  
B. Placeholders for results of asynchronous computations  
C. Locks  
D. Signals

Correct Answer: B  
Explanation: Await resolves when completed.

**Q15.** Work-stealing schedulers:
A. Assign work statically  
B. Move tasks from busy to idle workers dynamically  
C. Disable parallelism  
D. Only in kernels

Correct Answer: B  
Explanation: Balances load across threads.

**Q16.** Mutex vs RW-lock: RW-locks allow:
A. Only one reader  
B. Multiple concurrent readers, exclusive writer  
C. No writers  
D. Deadlock-free use

Correct Answer: B  
Explanation: Increases concurrency for read-heavy workloads.

**Q17.** SPSC/MPSC refer to:
A. Parser types  
B. Single/Multi Producer Single Consumer queues  
C. Lock types  
D. Type classes

Correct Answer: B  
Explanation: Queue designs for specific concurrency patterns.

**Q18.** Priority inversion occurs when:
A. Low-priority thread blocks high-priority thread indirectly  
B. Priority is boosted  
C. Threads yield  
D. Stack overflows

Correct Answer: A  
Explanation: Priority inheritance mitigates it.

**Q19.** Cooperative multitasking relies on:
A. Preemption by kernel  
B. Tasks yielding control explicitly  
C. Disabling interrupts  
D. Spinlocks

Correct Answer: B  
Explanation: Tasks must await/yield to switch.

**Q20.** Event loops are efficient for I/O because:
A. Polling is always best  
B. Multiplexed non-blocking I/O with callbacks/await  
C. One thread per connection  
D. Signals only

Correct Answer: B  
Explanation: Scales to many sockets without many threads.
