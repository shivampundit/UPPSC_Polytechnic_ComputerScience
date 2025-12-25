# Chapter 03: Processes and Threads

## Process Concept and States
A **process** is a program in execution, consisting of the program code, current activity, and resources allocated by the OS. Each process has a unique process identifier (PID).

**Process States:**
- **New:** Process is being created.
- **Ready:** Waiting to be assigned to a processor.
- **Running:** Instructions are being executed.
- **Waiting/Blocked:** Waiting for some event (e.g., I/O completion).
- **Terminated:** Process has finished execution.

## Process Control Block (PCB)
The PCB is a data structure maintained by the OS for each process. It contains:
- Process state
- Program counter
- CPU registers
- Memory management information
- Accounting information
- I/O status information

## Process Creation and Termination
- **Creation:** Initiated by system calls (e.g., fork in UNIX). Parent process creates child processes, forming a process tree.
- **Termination:** Occurs when process finishes execution or is killed by another process/system.

## Threads: Concept, Types, Benefits
A **thread** is the smallest unit of CPU execution within a process. Threads within the same process share code, data, and resources but have their own registers and stack.

**Types of Threads:**
- **User-level Threads:** Managed by user libraries, invisible to OS.
- **Kernel-level Threads:** Managed directly by the OS.

**Benefits:**
- Faster context switching
- Resource sharing
- Improved application responsiveness

## Multithreading Models
- **Many-to-One:** Many user threads mapped to one kernel thread.
- **One-to-One:** Each user thread maps to a kernel thread.
- **Many-to-Many:** Many user threads mapped to many kernel threads.

## Inter-Process Communication (IPC)
IPC allows processes to communicate and synchronize their actions. Methods include:
- **Pipes:** Unidirectional/bidirectional communication.
- **Message Queues:** Exchange messages between processes.
- **Shared Memory:** Multiple processes access common memory space.
- **Semaphores:** Synchronization primitives for signaling.

---
**Exam Tips:**
- Draw and explain process state diagrams.
- Know PCB structure and its importance.
- Compare user and kernel threads.
- List and explain IPC mechanisms.
