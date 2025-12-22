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

## 6. Visual Learning 🎨

### 📊 Diagram 1: Daisy Chain Priority System

> **Serial Priority Chain**
> 
> ```
>                    ┌──────────────┐
>                    │     CPU      │
>                    └───┬──────┬───┘
>                        │      │
>         Interrupt  ────┘      └──── Interrupt
>         Request Line            Acknowledge
>         (Common - OR)          (Grant Signal)
>              ║                      │
>     ════════╩═════════              │
>              ║                      │
>   Priority 1 (Highest)              │
>   ┌──────────────────┐              │
>   │    Device 1      │◄─────────────┘
>   │  (e.g., Timer)   │              │
>   └──────────┬───────┘              │
>              │Pass Grant?           │
>              │(If not requesting)   │
>              └──────────────────────┘
>              
>   Priority 2
>   ┌──────────────────┐              │
>   │    Device 2      │◄─────────────┘
>   │  (e.g., Disk)    │              │
>   └──────────┬───────┘              │
>              │Pass Grant?           │
>              │                      │
>              └──────────────────────┘
>              
>   Priority 3 (Lowest)
>   ┌──────────────────┐              │
>   │    Device 3      │◄─────────────┘
>   │  (e.g., Mouse)   │
>   └──────────────────┘
>   
>   Chain Logic:
>   • Device checks: Am I requesting interrupt?
>   • If YES: Capture grant, block propagation
>   • If NO: Pass grant to next device
> ```

**⚠️ Limitations:**
- 🔴 **Failure Propagation**: If Device 1 fails, Devices 2 & 3 can't get grant
- 🔴 **Fixed Priority**: Closest to CPU = Highest priority (inflexible)
- 🔴 **Starvation**: Low-priority devices may never get serviced

---

### 📊 Diagram 2: Parallel Priority (Priority Encoder)

> **Simultaneous Request Handling**
> 
> ```
>                    ┌──────────────────┐
>                    │  Priority        │
>                    │  Encoder         │
>                    │  (Interrupt      │
>                    │   Controller)    │
>                    └─────┬────────────┘
>                          │
>              ┌───────────┴────────────┐
>              │     Priority Logic     │
>              │   Selects Highest      │
>              └───────────┬────────────┘
>                          │
>              Interrupt Vector Address
>                          │
>                          ▼
>                    ┌──────────┐
>                    │   CPU    │
>                    └──────────┘
>   
>   Individual Request Lines:
>   
>   IRQ0 ──────►  Priority 0 (Highest - NMI)
>   IRQ1 ──────►  Priority 1 (Timer)
>   IRQ2 ──────►  Priority 2 (Keyboard)
>   IRQ3 ──────►  Priority 3 (Serial)
>   IRQ4 ──────►  Priority 4 (Disk)
>   IRQ5 ──────►  Priority 5 (Network)
>   IRQ6 ──────►  Priority 6 (Audio)
>   IRQ7 ──────►  Priority 7 (Mouse - Lowest)
>   
>   Encoder Output: 3-bit vector (000-111)
>   CPU uses vector to lookup ISR address
> ```

**✅ Advantages:**
- 🟢 **Fast**: Parallel comparison, immediate decision
- 🟢 **Flexible**: Programmable priorities
- 🟢 **Reliable**: No chain breakage issue
- 🟢 **Fair**: Can implement round-robin

---

### 🔄 Flowchart: Complete Interrupt Handling Cycle

```
┌─────────────────────────────────────┐
│ START: CPU Executing Program        │
│ PC = 2000, PSW = 0x03               │
└──────────────┬──────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│ Step 1: Execute Current Instruction  │
│ (e.g., ADD R1, R2)                   │
└──────────────┬───────────────────────┘
               │
               ▼
        ┌──────────────┐
        │  Interrupt   │
        │   Pending?   │
        └──┬───────┬───┘
      NO   │       │   YES
           │       │
           │       ▼
           │ ┌─────────────────────────┐
           │ │ Step 2: Check Maskable? │
           │ └──┬──────────────────┬───┘
           │    │ Masked           │ Enabled
           │    ▼                  ▼
           │ [Ignore]     ┌─────────────────┐
           │              │ Step 3: Finish  │
           │              │ Current Instr   │
           │              └────────┬────────┘
           │                       │
           │                       ▼
           │              ┌─────────────────┐
           │              │ Step 4: SAVE    │
           │              │ STATE           │
           │              │ • Push PC       │
           │              │ • Push PSW      │
           │              │ Stack: [2001,03]│
           │              └────────┬────────┘
           │                       │
           │                       ▼
           │              ┌─────────────────┐
           │              │ Step 5: Disable │
           │              │ Interrupts (IF=0)│
           │              └────────┬────────┘
           │                       │
           │                       ▼
           │              ┌─────────────────┐
           │              │ Step 6: Get     │
           │              │ Vector Address  │
           │              │ (e.g., 0x0040)  │
           │              └────────┬────────┘
           │                       │
           │                       ▼
           │              ┌─────────────────┐
           │              │ Step 7: Load ISR│
           │              │ PC ← M[Vector]  │
           │              │ PC = 0x5000     │
           │              └────────┬────────┘
           │                       │
           │                       ▼
           │              ┌─────────────────┐
           │              │ Step 8: Execute │
           │              │ ISR Code        │
           │              │ (Handle device) │
           │              └────────┬────────┘
           │                       │
           │                       ▼
           │              ┌─────────────────┐
           │              │ Step 9: IRET    │
           │              │ (Return from    │
           │              │  Interrupt)     │
           │              └────────┬────────┘
           │                       │
           │                       ▼
           │              ┌─────────────────┐
           │              │ Step 10: RESTORE│
           │              │ STATE           │
           │              │ • Pop PSW (0x03)│
           │              │ • Pop PC (2001) │
           │              │ • Enable IF     │
           │              └────────┬────────┘
           │                       │
           └───────────────────────┘
                          │
                          ▼
           ┌──────────────────────────┐
           │ Resume Original Program  │
           │ at PC = 2001             │
           └──────────────────────────┘
```

---

### 📊 Priority Resolution Example

**Scenario**: Multiple Simultaneous Interrupts

| Time | Device | IRQ Line | Action | Winner |
|:----:|:-------|:--------:|:-------|:-------|
| T₀ | - | - | CPU executing normal code | - |
| T₁ | Mouse | IRQ7 | Requests interrupt | - |
| T₁ | Keyboard | IRQ2 | Requests interrupt | - |
| T₁ | Disk | IRQ4 | Requests interrupt | - |
| T₂ | Priority Encoder | - | Evaluates: IRQ2 < IRQ4 < IRQ7 | **Keyboard** (IRQ2) |
| T₃ | CPU | - | Services Keyboard ISR | Keyboard served |
| T₄ | Priority Encoder | - | Evaluates remaining: IRQ4 < IRQ7 | **Disk** (IRQ4) |
| T₅ | CPU | - | Services Disk ISR | Disk served |
| T₆ | Priority Encoder | - | Only IRQ7 left | **Mouse** (IRQ7) |
| T₇ | CPU | - | Services Mouse ISR | Mouse served |

---

### 🎯 Interrupt Types Table

| Type | Maskable? | Priority | Source | Example |
|:-----|:---------:|:--------:|:-------|:--------|
| **NMI** | ❌ No | ⚡ Highest | Hardware | Power failure, Parity error |
| **Hardware** | ✅ Yes | High | External | Timer, Keyboard, Disk |
| **Software** | ✅ Yes | Medium | `INT n` | System call, Debug breakpoint |
| **Exception** | ❌ No | High | CPU | Divide by zero, Page fault |

---

### 💡 Nested Interrupts

> **Higher Priority Can Interrupt Lower Priority ISR**
> 
> ```
> Main Program:
> ──────────────────────────────────────────────
>               ▲                      ▲
>               │                      │
>         ┌─────┴────┐           ┌────┴─────┐
>         │ Low-Pri  │           │ Resume   │
>         │ ISR      │◄──────────┤          │
>         │ (Mouse)  │     ▲     │          │
>         └──────────┘     │     └──────────┘
>                    ┌─────┴────┐
>                    │ High-Pri │
>                    │ ISR      │
>                    │ (Disk)   │
>                    └──────────┘
>                    Preempts Mouse ISR!
> 
> Timeline:
> 1. Main program running
> 2. Mouse interrupt (low priority) → Enter Mouse ISR
> 3. Disk interrupt (high priority) → Preempt Mouse ISR
> 4. Execute Disk ISR
> 5. Return to Mouse ISR
> 6. Complete Mouse ISR
> 7. Return to main program
> ```

---

### 🔍 Vectored vs Non-Vectored Interrupts

**Vectored Interrupt:**
```
Device ──► Sends Vector (0x40) ──► CPU
                                    │
                                    ▼
                     CPU: PC ← M[0x40] (ISR address)
                     Direct jump to ISR! ✅
```

**Non-Vectored Interrupt:**
```
Device ──► Asserts IRQ line ──► CPU
                                 │
                                 ▼
                   CPU: PC ← Fixed Address (e.g., 0x0008)
                        │
                        ▼
                   Polling routine:
                   Check Device 1? No
                   Check Device 2? No
                   Check Device 3? Yes! ✅
                   
                   Jump to Device 3 ISR
                   (Slower - requires polling)
```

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
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 15: Interfaces and Ports](Chapter_15_Interfaces_and_Ports.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 17: Exceptions ➡️](Chapter_17_Exceptions.md)

</div>
