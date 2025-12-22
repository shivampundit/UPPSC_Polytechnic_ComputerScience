# Chapter 16: Interrupts

## 1. Chapter Objective
To explore the mechanism of Interrupts, how the CPU handles them, and how multiple simultaneous interrupts are prioritized (Daisy Chaining vs. Priority Encoder).

## 2. Syllabus Coverage
*   **Topic:** Interrupts.
*   **Module:** 04 (IO and Interrupts).

## 3. Conceptual Introduction
An **Interrupt** is a signal that demands immediate attention. It forces the CPU to stop its current program, save its state, handle the urgent event, and then resume exactly where it left off.
*   **Analogy:** A phone call interrupt while you are reading a book. You bookmark the page (Save PC), answer the call (ISR), and resume reading (Restore PC).

## 4. Core Theory Explanation

### A. The Interrupt Cycle
1.  **Request:** Device raises an Interrupt Request (IRQ).
2.  **Acknowledge:** CPU finishes current instruction and sends Interrupt Acknowledge (INTA).
3.  **Save State:** CPU pushes the Program Counter (PC) and Status Register (PSW) to the Stack.
4.  **Service:** CPU loads the address of the **Interrupt Service Routine (ISR)** into the PC.
5.  **Return:** After ISR, CPU executes `IRET` (Return from Interrupt), popping PC/PSW from Stack.

### B. Priority Handling
What if 3 devices interrupt at once? Who goes first?

#### 1. Daisy Chaining (Serial)
*   **Hardware:** A "Grant" line passes through devices in series.
*   **Logic:** The first device closest to the CPU that has a pending request "eats" the grant signal and blocks it from going further.
*   **Priority:** Fixed by physical position [web:86][web:96].

#### 2. Parallel Priority (Priority Encoder)
*   **Hardware:** A specialized chip (Interrupt Controller) accepts multiple lines.
*   **Logic:** It outputs the vector address of the highest priority active request.
*   **Priority:** Determined by internal logic, often programmable [web:91].

## 5. Definitions & Key Terminology
| Term | Definition |
| :--- | :--- |
| **ISR (Interrupt Service Routine)** | The small program that handles the specific interrupt (e.g., code to save keypress). |
| **Vectored Interrupt** | The device sends the address (vector) of its ISR to the CPU. |
| **Non-Vectored Interrupt** | The CPU jumps to a fixed default address and polls to find the source. |
| **Maskable Interrupt** | Can be disabled (ignored) by the CPU. |

## 6. Visual Learning

**DIAGRAM DESCRIPTION: Daisy Chain Priority**
*   **Components:** CPU, Device 1, Device 2, Device 3.
*   **Line:** "Interrupt Request" line is common (wired-OR) to CPU.
*   **Chain:** "Interrupt Acknowledge" (Grant) goes CPU $\rightarrow$ Dev 1 $\rightarrow$ Dev 2 $\rightarrow$ Dev 3.
*   **Logic:** If Dev 1 is requesting, it breaks the chain. If not, it passes the signal to Dev 2.

**FLOWCHART: Interrupt Handling**
Instruction Finish? (Yes) → Interrupt Pending? (Yes) → Push PC to Stack → Load Vector to PC → Execute ISR → Pop PC from Stack → Resume Main Program.

## 7. Working / Operation
**Scenario:** Disk Drive Interrupt
1.  Disk finishes reading. Sends IRQ.
2.  CPU completes current `ADD` instruction.
3.  CPU saves PC (Return Address) to Stack.
4.  CPU jumps to Disk ISR (Driver).
5.  Driver copies data from buffer to RAM.
6.  Driver executes `Return`.
7.  CPU restores PC and continues the next instruction.

## 8. Examples
*   **Real Life:** A fire alarm (Non-maskable interrupt). You stop everything immediately.
*   **Tech:** Moving a mouse generates interrupts to update the cursor position 60 times a second.

## 9. Lecturer Notes
*   **Crucial Step:** Emphasize **State Saving**. If the CPU doesn't save the PC and Flags, it can never go back to the main program correctly. The system would crash.
*   **Nesting:** Explain that higher priority interrupts can interrupt lower priority ISRs (Nested Interrupts).

## 10. Exam-Oriented Highlights
*   **Q:** What is the difference between Vectored and Non-Vectored? **A:** Vectored provides the address of the ISR; Non-vectored requires the CPU to poll devices to find the address.
*   **Q:** In Daisy Chaining, which device has highest priority? **A:** The one physically closest to the CPU [web:91].

## 11. Summary
Interrupts allow asynchronous hardware events to pause the synchronous CPU. Handling involves **Saving State**, executing the **ISR**, and **Restoring State**. Priority mechanisms like **Daisy Chaining** ensure the most critical events are handled first.
