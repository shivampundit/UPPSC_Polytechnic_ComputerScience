# Operating Systems – Chapter 04: Process Synchronization (MCQs)

1) The critical section problem concerns:
A. Dead process revival
B. Coordinating access to shared resources among concurrent processes
C. Kernel boot time
D. Disk quotas
Answer: B
Explanation: Ensures mutual exclusion and progress for shared resource access.

2) A correct solution must satisfy:
A. Mutual exclusion, bounded waiting, progress
B. Mutual exclusion only
C. Progress only
D. Bounded waiting only
Answer: A
Explanation: Three classic requirements of critical section solutions.

3) Peterson’s algorithm works for:
A. Any number of processes
B. Two processes
C. One process only
D. Hardware-only synchronization
Answer: B
Explanation: Peterson’s algorithm is for two processes with busy waiting.

4) A semaphore initialized to 1 used for mutual exclusion is called:
A. Counting semaphore
B. Binary semaphore (mutex)
C. Condition variable
D. Monitor
Answer: B
Explanation: Binary semaphore enforces mutual exclusion.

5) Which statement about busy waiting is TRUE?
A. Always more efficient than blocking
B. Wastes CPU cycles while waiting
C. Eliminates race conditions
D. Required by all OSes
Answer: B
Explanation: Busy waiting spins, consuming CPU without doing useful work.

6) The readers-writers problem focuses on:
A. Preventing readers from reading
B. Coordinating multiple readers and writers for shared data
C. Eliminating writers completely
D. CPU scheduling fairness
Answer: B
Explanation: Aim is to allow concurrent readers but exclusive writers.

7) What is a monitor?
A. A display device
B. A synchronization construct with mutual exclusion and condition variables
C. A file system tool
D. A bootloader
Answer: B
Explanation: Monitors provide structured synchronization in high-level languages.

8) Which can cause deadlock?
A. Mutual exclusion
B. Hold and wait
C. No preemption
D. Circular wait
Answer: All of the above
Explanation: Coffman conditions: all four are necessary for deadlock.

9) Which primitive is atomic?
A. test-and-set
B. printf
C. malloc
D. fopen
Answer: A
Explanation: Atomic hardware instructions implement low-level synchronization.

10) Starvation differs from deadlock because:
A. Starvation involves circular wait
B. Deadlock involves resource preemption
C. Starvation is indefinite postponement; deadlock is cyclic waiting among processes
D. They’re the same
Answer: C
Explanation: Starvation is prolonged blocking; deadlock is circular waiting.

11) A mutex ensures:
A. Multiple threads enter critical section simultaneously
B. Exclusive access to a resource
C. Only reader access
D. Only writer access
Answer: B
Explanation: Mutex allows one thread at a time in critical section.

12) Reader-writer locks are useful when:
A. Writes are dominant
B. Reads are dominant and can proceed concurrently
C. No reads occur
D. Only one thread exists
Answer: B
Explanation: RW locks allow multiple readers, single writer.

13) Busy waiting occurs when:
A. Thread sleeps awaiting signal
B. Thread spins checking a condition repeatedly
C. IO completes
D. Memory is freed
Answer: B
Explanation: Spinlocks implement busy-wait loops to avoid context switches.

14) Priority inversion can be mitigated by:
A. Removing priorities
B. Priority inheritance protocol
C. Increasing time slice only
D. Disabling interrupts
Answer: B
Explanation: Priority inheritance lets low-priority holder inherit higher priority temporarily.

15) Deadlock prevention strategy “no hold and wait” means:
A. Processes request all resources at once
B. Processes hold indefinitely
C. Processes cannot release resources
D. Use non-preemptive scheduling only
Answer: A
Explanation: Requiring all resources upfront breaks hold-and-wait condition.

16) Condition variables are used with:
A. Mutexes to wait/signal based on predicate changes
B. Filesystems
C. Signals only
D. Device drivers only
Answer: A
Explanation: Condvars block threads until condition becomes true while holding mutex.

17) Atomic operations guarantee:
A. Interrupts always occur
B. Operation completes indivisibly without interference
C. Memory leaks
D. Context switches
Answer: B
Explanation: The operation appears as a single uninterruptible step.

18) Semaphores can be counting or binary; binary semaphore is similar to:
A. Condition variable
B. Mutex
C. Spinlock only
D. File lock
Answer: B
Explanation: Binary semaphore controls exclusive access like a mutex.

19) Livelock differs from deadlock because:
A. Processes actively change state but make no progress
B. Processes wait forever
C. Memory leaks occur
D. Disk fills up
Answer: A
Explanation: In livelock, threads respond to each other endlessly without proceeding.

20) Barrier synchronization is useful for:
A. Allowing threads to run independently
B. Making threads wait until all reach a certain point
C. Eliminating scheduling
D. Disabling preemption
Answer: B
Explanation: Barriers coordinate phases in parallel programs.
