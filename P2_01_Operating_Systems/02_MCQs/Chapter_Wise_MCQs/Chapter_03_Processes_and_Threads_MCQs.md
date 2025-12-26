# Operating Systems – Chapter 03: Processes and Threads (MCQs)

1) A process is best defined as:
A. A program stored on disk
B. An instance of a program in execution with its context
C. A compiler stage
D. A device interrupt
Answer: B
Explanation: Process = executing program + code, data, stack, registers, PCB.

2) Which is NOT typically in a PCB?
A. Process state
B. Program counter
C. Cache associativity
D. CPU registers
Answer: C
Explanation: PCB stores execution context; cache details aren’t per-process.

3) Which state means the process is ready to run when scheduled?
A. New
B. Ready
C. Running
D. Terminated
Answer: B
Explanation: Ready = eligible to run awaiting CPU.

4) Threads within a process share:
A. Code, data, and OS kernel
B. Code, data, and address space
C. Only stack
D. Nothing
Answer: B
Explanation: Threads share process address space; each has its own stack.

5) Which is NOT an IPC mechanism?
A. Pipes
B. Message queues
C. Shared memory
D. Disk formatting
Answer: D
Explanation: Disk formatting isn’t IPC.

6) Which correctly pairs models?
A. User-level threads: scheduled by kernel
B. Kernel-level threads: scheduled by runtime library
C. Many-to-one: many user threads to one kernel thread
D. One-to-one: many user threads mapped to one kernel thread
Answer: C
Explanation: Many-to-one maps all user threads onto a single kernel thread.

7) Context switching involves:
A. Recompiling the program
B. Saving/restoring CPU registers and state
C. Disk defragmentation
D. Device enumeration
Answer: B
Explanation: Switch saves current process state and loads the next one.

8) Which policy can cause starvation?
A. Round-robin
B. Priority scheduling without aging
C. FCFS
D. Multilevel feedback queue with aging
Answer: B
Explanation: High-priority jobs can indefinitely delay low-priority ones.

9) The parent-child relationship in UNIX is formed via:
A. exec()
B. fork()
C. mount()
D. chmod()
Answer: B
Explanation: fork creates a child; wait/exec manage subsequent behavior.

10) Which is TRUE about threads?
A. Heavier than processes; slower creation
B. Lighter than processes; faster creation and context switches
C. Require separate address spaces
D. Cannot share open files
Answer: B
Explanation: Threads are lightweight; they share process resources.

11) A process’s PCB stores:
A. Only source code
B. CPU registers, state, memory info, I/O status
C. Only file names
D. GPU settings
Answer: B
Explanation: PCB holds process execution context and management info.

12) In UNIX, `fork()` returns:
A. 0 to parent, child PID to child
B. Child PID to parent, 0 to child
C. -1 to both
D. 1 to parent only
Answer: B
Explanation: Parent gets child PID; child gets 0.

13) Context switch saves and restores:
A. Only the stack pointer
B. CPU registers and program counter
C. File system metadata
D. Network packets
Answer: B
Explanation: The scheduler saves/restores CPU state when switching.

14) User-level threads disadvantage:
A. No portability
B. Blocking a thread on I/O can block the entire process
C. Requires kernel modules
D. Slow creation
Answer: B
Explanation: Kernel sees one entity; blocking affects all user threads.

15) Benefit of kernel threads:
A. None
B. Kernel can schedule threads independently on multiple CPUs
C. Always faster than user threads
D. Eliminates locking needs
Answer: B
Explanation: Kernel threads enable true parallelism and fair scheduling.

16) Thread-safe functions:
A. Modify global state without locks
B. Avoid shared mutable state or use proper synchronization
C. Always slower
D. Use signals only
Answer: B
Explanation: Thread safety requires avoiding races via design or locking.

17) Zombie process is:
A. Still running compute-intensive job
B. Process that has terminated but not yet reaped by parent
C. Kernel thread
D. Daemon
Answer: B
Explanation: Zombie remains in process table until parent calls wait.

18) Orphan process occurs when:
A. Parent terminates before child and init/adoptive process re-parents
B. Child kills parent
C. Signals are blocked
D. File closed
Answer: A
Explanation: Orphans get adopted by init/systemd.

19) `exec()` after `fork()` is commonly used to:
A. Clone memory only
B. Spawn a new program in the child process
C. Resize the stack
D. Mount devices
Answer: B
Explanation: fork creates a copy; exec replaces child with target program.

20) Thread synchronization primitive typically used for mutual exclusion:
A. Semaphore (counting only)
B. Mutex (binary lock)
C. printf
D. sleep
Answer: B
Explanation: Mutex provides exclusive access to critical sections.
