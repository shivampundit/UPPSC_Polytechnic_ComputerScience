# Chapter 2: System Calls and System Programs

## System Calls

A system call is the programmatic interface through which a user-mode process requests a service from the kernel.

### System Call Mechanism

```
User Program          │          Kernel
                      │
  read(fd, buf, n)    │
       │              │
  ┌────↓──────┐       │
  │ Library   │       │
  │ wrapper   │       │      ┌──────────────────┐
  │ (libc)    │──trap──────→│  System Call      │
  └───────────┘   INT 0x80  │  Handler (kernel) │
                  / sysenter │  → do_read()      │
                      │      └──────────────────┘
                      │              │
                      │         return result
```

### Types of System Calls

| Category | Examples | Description |
|---|---|---|
| **Process control** | fork(), exec(), wait(), exit(), kill() | Create, execute, terminate processes |
| **File management** | open(), close(), read(), write(), lseek() | File operations |
| **Device management** | ioctl(), read(), write() | Device I/O |
| **Information maintenance** | getpid(), alarm(), time(), uname() | System/process info |
| **Communication** | pipe(), shmget(), msgget(), socket() | IPC and networking |
| **Protection** | chmod(), chown(), umask(), setuid() | Access control |

### System Call Parameter Passing

| Method | Description |
|---|---|
| **Registers** | Parameters passed in CPU registers (fast, limited) |
| **Memory table** | Address of parameter block passed in register (Linux: struct on stack) |
| **Stack** | Parameters pushed onto stack; kernel pops them |

---

## System Programs

System programs provide a convenient environment for program development and execution. They are above system calls but below user applications.

### Categories

| Category | Programs | Function |
|---|---|---|
| **File management** | ls, cp, mv, rm, mkdir, find | Create, delete, rename, list files |
| **Status information** | ps, top, df, du, who, date | System and process status |
| **File modification** | vi, nano, sed, awk | Text editing and processing |
| **Programming support** | gcc, gdb, make, ld | Compilers, debuggers, linkers |
| **Program loading** | ld.so, loader | Load executables into memory |
| **Communication** | ssh, ftp, mail, ping | Network and inter-user communication |
| **Background services** | cron, syslogd, httpd, sshd | Daemons providing system services |

---

## Modes of Operation

| Mode | Privilege | Code Running |
|---|---|---|
| **User mode** | Restricted — cannot access hardware directly | Application programs |
| **Kernel mode** | Full access to hardware and all instructions | OS kernel, drivers, interrupt handlers |

**Mode bit:** Hardware flag (0 = kernel, 1 = user). System call triggers trap → switch to kernel mode → execute → return to user mode.

### Privileged vs. Non-Privileged Instructions

| Privileged (kernel only) | Non-privileged (user mode) |
|---|---|
| I/O instructions | Arithmetic, logic operations |
| Interrupt management | Memory access (within allocated) |
| Timer manipulation | Branch instructions |
| Modify mode bit | System call invocation |
| Access hardware registers | User-space memory operations |

---

## System Boot Process

```
1. Power on → BIOS/UEFI firmware runs POST (Power-On Self Test)
2. BIOS finds boot device → loads bootloader (GRUB, Windows Boot Manager)
3. Bootloader loads kernel into memory
4. Kernel initializes hardware, mounts root file system
5. Kernel starts init process (PID 1): systemd (Linux), init (Unix)
6. Init starts system services → reaches login prompt or GUI
```
