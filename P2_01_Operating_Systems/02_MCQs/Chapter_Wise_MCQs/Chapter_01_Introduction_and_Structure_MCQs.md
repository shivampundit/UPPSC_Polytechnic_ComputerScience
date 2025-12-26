# Operating Systems – Chapter 01: Introduction and Structure (MCQs)

Each question has one correct option. Answers include brief explanations.

1) Which is NOT a primary function of an Operating System?
A. Process management
B. Memory management
C. Hardware manufacturing
D. File system management
Answer: C
Explanation: OS manages resources; it doesn’t manufacture hardware.

2) Which statement best describes an OS?
A. A compiler translating high-level code to machine code
B. A system software managing hardware and software resources
C. A device driver for a specific peripheral
D. An application for document editing
Answer: B
Explanation: OS is system software orchestrating all resources.

3) Which mode allows the OS to execute privileged instructions?
A. User mode
B. Kernel mode
C. Hypervisor mode only
D. BIOS mode only
Answer: B
Explanation: Privileged instructions run in kernel (supervisor) mode.

4) Which OS type processes one job at a time and completes it before starting the next?
A. Batch
B. Time-sharing
C. Real-time
D. Distributed
Answer: A
Explanation: Batch OS groups jobs and processes sequentially.

5) The OS component handling interaction with specific hardware devices is:
A. Shell
B. Scheduler
C. Device driver
D. Loader
Answer: C
Explanation: Drivers provide the interface between OS and devices.

6) Which structure provides a user interface to the OS via commands?
A. Kernel
B. Shell
C. File system
D. Memory manager
Answer: B
Explanation: Shell is the command interpreter (CLI or GUI).

7) Which layer abstracts storage into files and directories?
A. Process management layer
B. Memory management layer
C. File system layer
D. I/O processing layer only
Answer: C
Explanation: File system organizes and manages persistent storage.

8) The “monolithic” OS architecture is characterized by:
A. Microservices communicating via message passing
B. All services running in kernel space as one large binary
C. Only user-space services
D. Hardware abstraction removed
Answer: B
Explanation: Monolithic kernels include most services in kernel space.

9) In microkernel design, most services run in:
A. Kernel space
B. User space
C. Firmware-only space
D. Hypervisor space
Answer: B
Explanation: Microkernels minimize kernel code; services run in user space.

10) Which is NOT an OS example?
A. Linux
B. Windows
C. macOS
D. GCC
Answer: D
Explanation: GCC is a compiler, not an operating system.

11) Which is a key advantage of a modular kernel?
A. Easier to extend with loadable modules
B. No need for device drivers
C. Eliminates kernel mode entirely
D. Only supports batch processing
Answer: A
Explanation: Modular kernels can add/remove functionality via modules.

12) The command interpreter that provides a CLI is called the:
A. Kernel
B. Shell
C. Scheduler
D. MMU
Answer: B
Explanation: The shell interprets user commands to interact with the OS.

13) Which is TRUE about GUI vs CLI?
A. GUI is always faster than CLI
B. CLI enables scripting and automation; GUI is visual and interactive
C. CLI cannot manage files
D. GUI cannot run system programs
Answer: B
Explanation: CLI is scriptable; GUI provides visual interaction.

14) A Type-1 (bare-metal) hypervisor runs:
A. On top of an existing OS
B. Directly on hardware without a host OS
C. Only in user space
D. Only in firmware
Answer: B
Explanation: Type-1 hypervisors run on hardware and host guest OSes.

15) Typical device drivers run in:
A. User space only
B. Kernel space
C. BIOS only
D. Hypervisor only
Answer: B
Explanation: Drivers commonly run in kernel space for privileged hardware access.

16) Distributed OS aims to:
A. Minimize networking
B. Present multiple machines as a single coherent system
C. Replace file systems
D. Remove processes entirely
Answer: B
Explanation: Distributed OS abstracts a cluster as one system.

17) Embedded OS constraints usually include:
A. Unlimited memory and CPU
B. Tight memory/CPU budgets and real-time needs
C. No hardware interaction
D. Only batch processing
Answer: B
Explanation: Embedded systems have limited resources and timing constraints.

18) The bootloader’s primary role is to:
A. Manage user accounts
B. Initialize hardware and load the kernel
C. Mount network file systems
D. Provide GUI
Answer: B
Explanation: Bootloaders initialize hardware and hand off control to the kernel.

19) Library call vs system call:
A. Both enter kernel mode
B. Library calls run in user mode; system calls enter kernel mode
C. System calls run in user mode only
D. Library calls always do I/O
Answer: B
Explanation: System calls trap to kernel; library calls stay in user space.

20) An OS service that enforces access to resources is:
A. Compiler
B. Authorization
C. Spreadsheet
D. Text editor
Answer: B
Explanation: Authorization determines permitted actions on resources.
