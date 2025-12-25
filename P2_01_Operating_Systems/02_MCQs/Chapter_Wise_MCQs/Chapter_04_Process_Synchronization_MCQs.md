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
