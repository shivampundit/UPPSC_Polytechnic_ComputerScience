# Chapter 02: System Calls and Programs

## System Calls: Definition and Purpose
System calls are the primary way for user programs to interact with the operating system. They provide an interface for requesting services from the OS, such as file operations, process management, and device control. System calls act as a controlled entry point into kernel mode, ensuring security and stability.

## Types of System Calls
1. **Process Control:**
   - Create, terminate, and manage processes (e.g., fork, exec, exit, wait in UNIX).
2. **File Management:**
   - Create, open, read, write, close, delete files (e.g., open, read, write, close).
3. **Device Management:**
   - Request and release devices, read/write device data (e.g., ioctl, read, write).
4. **Information Maintenance:**
   - Get/set system data, time, attributes (e.g., getpid, alarm, sleep).
5. **Communication:**
   - Send/receive messages, establish connections (e.g., pipe, shmget, mmap, socket).

## System Call Implementation
- **User Mode vs Kernel Mode:** System calls switch the CPU from user mode to kernel mode to execute privileged instructions.
- **API (Application Programming Interface):** Most OSes provide a high-level API (like POSIX) that wraps system calls for easier use.
- **Trap Instruction:** A special instruction (trap) is used to switch to kernel mode and invoke the system call handler.
- **Return to User Mode:** After the system call is serviced, control returns to user mode.

## Example System Calls in UNIX/Linux
- `fork()`: Creates a new process.
- `exec()`: Loads a new program into a process.
- `exit()`: Terminates a process.
- `wait()`: Waits for a child process to finish.
- `open()`, `read()`, `write()`, `close()`: File operations.
- `kill()`: Sends a signal to a process.
- `pipe()`, `dup()`, `mmap()`: IPC and memory management.

## OS Programs and Utilities
- **System Programs:** Provide a convenient environment for program development and execution (e.g., compilers, assemblers, editors, debuggers).
- **Utility Programs:** Perform common tasks like file manipulation, status information, and system monitoring (e.g., cp, mv, top, ps).

---
## Advanced Topics
- **ABI vs API:** The binary interface (calling convention, registers) vs source-level API; syscall numbers and stubs.
- **Syscall Overhead:** Mode switches, TLB/branch predictor impacts; mitigations via VDSO and batching.
- **Seccomp:** Filter syscalls with BPF to reduce attack surface; per-process sandboxing.
- **Capabilities:** Fine-grained privileges replacing full root; `CAP_NET_ADMIN`, `CAP_SYS_ADMIN`, etc.
- **eBPF Hooks:** Tracepoints/kprobes for syscall analysis and performance tuning.
- **Async I/O (AIO/io_uring):** Low-overhead submission/completion queues for high-performance IO.
- **Signals & Reentrancy:** Async signals, sigaction, SA_RESTART; writing reentrant handlers safely.
- **FUSE:** Filesystems in user space via `/dev/fuse`; implementing custom FS without kernel code.
- **Memory-Mapped I/O:** Shared mappings, copy-on-write semantics, page cache interactions.
- **Namespace Isolation:** `clone()` flags for PID, mount, net namespaces; foundation of containers.
