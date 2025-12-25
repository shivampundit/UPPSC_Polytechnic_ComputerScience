# Chapter 01: Introduction and Structure

## What is an Operating System (OS)?
An Operating System (OS) is system software that manages computer hardware, software resources, and provides common services for computer programs. It acts as an intermediary between users and the computer hardware.

## Functions and Objectives of OS
- **Process Management:** Handles creation, scheduling, and termination of processes.
- **Memory Management:** Allocates and deallocates memory space as needed by programs.
- **File System Management:** Manages files on storage devices, including creation, deletion, and access control.
- **Device Management:** Controls and coordinates use of hardware devices.
- **Security and Protection:** Ensures authorized access and protects data.
- **User Interface:** Provides interfaces like CLI (Command Line Interface) and GUI (Graphical User Interface).

## Types of Operating Systems
- **Batch OS:** Executes batches of jobs with minimal user interaction.
- **Time-Sharing OS:** Allows multiple users to use the system interactively at the same time.
- **Real-Time OS:** Provides immediate processing and response for critical tasks.
- **Distributed OS:** Manages a group of independent computers and makes them appear as a single computer.
- **Embedded OS:** Designed for embedded systems like appliances, cars, etc.

## OS Structure
- **Monolithic Kernel:** All OS services run in kernel space (e.g., UNIX).
- **Layered Structure:** OS is divided into layers, each built on top of lower ones (e.g., THE OS).
- **Microkernel:** Only essential services run in kernel mode; others run in user mode (e.g., QNX, Minix).
- **Modular:** OS is divided into separate modules that can be loaded/unloaded as needed (e.g., Linux modules).

## System Components and Services
- **Process Management**
- **Main Memory Management**
- **File Management**
- **I/O System Management**
- **Secondary Storage Management**
- **Networking**
- **Protection System**
- **Command Interpreter System**

## System Calls and OS Interface
System calls provide the interface between a process and the OS. They allow user-level processes to request services from the OS, such as file operations, process control, and device management.

---
**Exam Tips:**
- Be able to define OS and list its main functions.
- Know the differences between OS types and kernel structures.
- Understand the role of system calls.
