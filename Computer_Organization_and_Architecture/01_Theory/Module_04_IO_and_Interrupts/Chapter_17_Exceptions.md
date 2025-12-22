# Chapter 17: Exceptions

## 1. Chapter Objective
To distinguish "Exceptions" (Internal Software Interrupts) from hardware interrupts, and classify them into Faults, Traps, and Aborts.

## 2. Syllabus Coverage
*   **Topic:** Exceptions.
*   **Module:** 04 (IO and Interrupts).

## 3. Conceptual Introduction
While Interrupts come from **outside** the CPU (Hardware), Exceptions come from **inside** (Software/Execution errors).
*   **Definition:** An event occurring *during* program execution that disrupts the normal flow.
*   **Examples:** Dividing by zero, trying to access protected memory, or an invalid opcode [web:87][web:92].

## 4. Core Theory Explanation

### A. Classification of Exceptions
1.  **Traps (Software Interrupts):**
    *   Intentional. Used for System Calls (calling OS functions).
    *   **Return:** Returns to the *next* instruction.
2.  **Faults:**
    *   Correctable errors.
    *   Example: **Page Fault** (Data not in RAM). The OS loads the page and re-executes the instruction.
    *   **Return:** Returns to the *same* instruction (to retry it).
3.  **Aborts:**
    *   Fatal errors. Hardware failure or severe corruption.
    *   **Action:** Terminate the process (Blue Screen of Death) [web:97].

### B. Exception Handling Process
Similar to interrupts, but synchronous to the instruction clock.
1.  **Detection:** ALU or MMU (Memory Management Unit) detects error.
2.  **Trap:** Control transfers to the OS kernel.
3.  **Handler:** OS runs the specific Exception Handler (e.g., "Divide by Zero" handler).
4.  **Action:** Kill program OR Fix and Resume.

## 5. Definitions & Key Terminology
| Term | Definition |
| :--- | :--- |
| **Synchronous** | Happens at a predictable time (when the specific instruction executes). |
| **Asynchronous** | Happens at unpredictable times (Hardware Interrupts). |
| **Trap Vector** | The address of the exception handler. |
| **System Call** | A deliberate exception triggered by a user program to request OS services. |

## 6. Visual Learning

### 📊 Comparison Table: Interrupts vs Exceptions

| Feature | 🔵 Interrupt | 🔴 Exception |
|:--------|:-------------|:-------------|
| **Source** | External Hardware (Disk, Network, Timer) | Internal CPU (ALU, MMU, FPU) |
| **Timing** | ⏰ Asynchronous (Random, unpredictable) | ⏱️ Synchronous (Tied to instruction) |
| **Cause** | 📡 Event (IO ready, timer tick) | ❌ Error or Software Request (INT n) |
| **Maskable?** | ✅ Often Yes (can be disabled) | ❌ Generally No (Cannot ignore div by 0) |
| **Predictability** | Unpredictable | Reproducible |
| **Example** | Mouse click, Network packet | Divide by zero, Page fault, Overflow |
| **Recovery** | Continue normally | May terminate program |

---

### 🎯 Exception Categories

**Faults** (Recoverable):
```
• Page Fault → Load page from disk → Retry instruction ✅
• Alignment Fault → Fix address → Retry ✅
```

**Traps** (Intentional):
```
• System Call (INT 0x80) → Execute kernel service → Continue ✅
• Breakpoint (INT 3) → Debugger stops → Inspect state 🔍
```

**Aborts** (Fatal):
```
• Double Fault → Cannot recover → System crash 💥
• Machine Check → Hardware error → Shutdown ⚠️
```

**DIAGRAM DESCRIPTION: Exception Flow**
*   **User Mode:** Program executing.
*   **Event:** Instruction `DIV R1, 0` executes.
*   **Transition:** CPU switches to **Kernel Mode**.
*   **Handler:** Jump to Vector Table Index 0 (Divide Error).
*   **Termination:** OS kills the application and displays error.

## 7. Working / Operation
**Scenario: Page Fault**
1.  Instruction: `LOAD R1, [Address X]`.
2.  MMU check: "Address X is not in RAM (it's on disk)."
3.  Exception: MMU triggers Page Fault.
4.  OS Handler: Pauses program. Reads data from Disk to RAM.
5.  Retry: OS returns execution to the **same** `LOAD` instruction.
6.  Success: Instruction now succeeds.

## 8. Examples
*   **Debugging:** Breakpoints in IDEs are implemented using "Trap" exceptions. When the CPU hits the breakpoint, it triggers an exception to let the Debugger take over.

## 9. Lecturer Notes
*   **Key Distinction:** "Interrupts are for the **Device's** benefit (I need service!). Exceptions are for the **CPU's** benefit (I can't process this!)."
*   **Safety:** Explain that exceptions are the primary mechanism for memory protection (preventing one app from crashing another).

## 10. Exam-Oriented Highlights
*   **Q:** Is "Division by Zero" an interrupt or exception? **A:** Exception (Internal fault).
*   **Q:** What happens after a Page Fault is handled? **A:** The instruction that caused it is **re-executed**.

## 11. Summary
**Exceptions** are synchronous internal events handling errors (Faults) or system calls (Traps). Unlike hardware interrupts, they often require the CPU to either kill the process or fix the condition (like loading memory) and retry the instruction.
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 16: Interrupts](Chapter_16_Interrupts.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 18: Modes of Data Transfer ➡️](../Module_05_Data_Transfer_Modes_and_Communication/Chapter_18_Modes_of_Data_Transfer.md)

</div>
