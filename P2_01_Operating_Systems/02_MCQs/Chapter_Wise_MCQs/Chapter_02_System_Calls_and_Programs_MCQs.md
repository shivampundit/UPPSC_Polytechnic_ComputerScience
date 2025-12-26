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

11) Which instruction triggers entry to kernel for a system call?
A. mov
B. trap/syscall
C. nop
D. jmp user
Answer: B
Explanation: A trap/syscall instruction switches to kernel mode and invokes the handler.

12) POSIX provides:
A. A hardware bus standard
B. A portable API specification for OS services
C. A programming language
D. A GUI library only
Answer: B
Explanation: POSIX defines standard OS interfaces across UNIX-like systems.

13) `exec()` does:
A. Creates a new process
B. Replaces the current process image with a new program
C. Terminates the kernel
D. Only changes priority
Answer: B
Explanation: exec loads a new program into the calling process.

14) `wait()` is used to:
A. Pause the CPU
B. Synchronize with child process termination
C. Allocate memory
D. Change working directory
Answer: B
Explanation: Parents call wait to reap child exit status.

15) The `ioctl` system call is used for:
A. Standardized file I/O only
B. Device-specific control operations
C. Network routing only
D. Process scheduling
Answer: B
Explanation: ioctl performs device-specific commands not covered by regular I/O.

16) System call parameter passing often uses:
A. Registers and/or user-space memory pointers
B. Only global variables
C. Environment variables
D. BIOS interrupts only
Answer: A
Explanation: Parameters are passed via registers or pointers validated by kernel.

17) VDSO (Virtual Dynamic Shared Object) helps by:
A. Eliminating all syscalls
B. Accelerating certain kernel services in user space (e.g., gettimeofday)
C. Replacing the CPU scheduler
D. Disabling signals
Answer: B
Explanation: VDSO maps helper routines to avoid costly kernel transitions.

18) Return value -1 from a system call typically indicates:
A. Success
B. Kernel panic
C. Error with `errno` set
D. Infinite loop
Answer: C
Explanation: Syscalls use -1 with errno for error reporting.

19) `pipe()` provides:
A. Shared memory segment
B. An anonymous unidirectional byte stream for IPC
C. File locking only
D. Network socket exclusively
Answer: B
Explanation: Pipes implement simple IPC via byte streams.

20) `mmap()` is used to:
A. Map files or devices into memory address space
B. Create processes
C. Send signals
D. Change file permissions
Answer: A
Explanation: mmap maps pages to enable memory-mapped I/O or shared memory.
