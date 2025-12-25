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
