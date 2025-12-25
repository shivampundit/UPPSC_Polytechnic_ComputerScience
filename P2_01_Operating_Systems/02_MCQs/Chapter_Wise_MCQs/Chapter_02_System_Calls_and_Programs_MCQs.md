# Operating Systems – Chapter 02: System Calls and Programs (MCQs)

1) System calls act as:
A. Hardware interrupts
B. The interface between user programs and OS services
C. BIOS routines only
D. GUI libraries
Answer: B
Explanation: System calls provide controlled access to kernel services.

2) Which is NOT a common system call category?
A. Process control
B. File manipulation
C. Graphics rendering
D. Device manipulation
Answer: C
Explanation: Graphics rendering is library-level, not a kernel syscall category.

3) Which transition occurs during a system call?
A. Kernel → User mode
B. User → Kernel mode
C. Kernel → Hypervisor mode
D. User → BIOS mode
Answer: B
Explanation: System call traps into kernel to execute privileged operations.

4) Which function typically creates a new process in UNIX-like systems?
A. exec()
B. fork()
C. open()
D. wait()
Answer: B
Explanation: fork() clones the calling process; exec() replaces its image.

5) The `exec()` family of calls:
A. Terminates a process
B. Replaces the process’s memory image with a new program
C. Creates a thread
D. Blocks a process until a child exits
Answer: B
Explanation: exec loads a new executable into the current process.

6) Which call waits for child process termination?
A. wait()
B. kill()
C. sleep()
D. dup()
Answer: A
Explanation: wait() blocks until a child changes state.

7) Which call opens a file and returns a descriptor?
A. read()
B. write()
C. open()
D. close()
Answer: C
Explanation: open() returns a file descriptor for subsequent operations.

8) Which call changes file permissions?
A. chmod()
B. chown()
C. stat()
D. mount()
Answer: A
Explanation: chmod modifies permission bits on the file.

9) Which is TRUE of system call overhead?
A. Zero-cost; identical to function calls
B. Higher than regular calls due to mode switch and validation
C. Only occurs on real-time systems
D. Only on distributed OS
Answer: B
Explanation: Trap, validation, and context switching add overhead.

10) Which structure stores metadata about an open file in UNIX?
A. PCB
B. inode
C. superblock
D. file descriptor table entry
Answer: D
Explanation: The process’s file descriptor table maps to kernel file objects.
