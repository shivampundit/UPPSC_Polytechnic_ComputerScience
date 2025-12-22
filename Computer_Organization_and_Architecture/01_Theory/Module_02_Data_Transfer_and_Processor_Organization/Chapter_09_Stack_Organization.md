# Chapter 09: Stack Organization

## 1. Chapter Objective
To explain the LIFO (Last-In-First-Out) stack mechanism, differentiating between Register Stacks and Memory Stacks, and detailing PUSH/POP operations.

## 2. Syllabus Coverage
*   **Topic:** Stack organization.
*   **Module:** 02 (Data Transfer and Processor Organization).

## 3. Conceptual Introduction
A **Stack** is a storage structure that follows the **LIFO** principle. The last item put in is the first one taken out.
*   **Analogy:** A stack of plates in a cafeteria. You can only take the top plate (POP) or add a plate to the top (PUSH). You cannot access the bottom plate directly.

## 4. Core Theory Explanation
There are two ways to implement a stack in a computer:

### A. Register Stack (Hardware Stack)
*   **Concept:** A dedicated collection of finite registers (e.g., 64 registers).
*   **Components:**
    *   **SP (Stack Pointer):** Holds the address of the Top of Stack (TOS).
    *   **Stack Limits:** Hardware flags for **FULL** (cannot push) and **EMPTY** (cannot pop) [web:47].
*   **Pros:** Extremely fast (no memory access).
*   **Cons:** Limited size (expensive hardware).

### B. Memory Stack (Software Stack)
*   **Concept:** A reserved section of the main RAM is used as the stack.
*   **Components:**
    *   **SP:** A CPU register holding the memory address of the TOS.
    *   **Growth:** Typically grows **downwards** (towards lower memory addresses) [web:52][web:57].
*   **Pros:** Huge size (limited only by RAM).
*   **Cons:** Slower (requires memory cycles).

## 5. Definitions & Key Terminology
| Term | Definition |
| :--- | :--- |
| **SP (Stack Pointer)** | The register tracking the current top element. |
| **PUSH** | The operation to insert data onto the stack. |
| **POP** | The operation to remove data from the stack. |
| **Stack Overflow** | Trying to PUSH when the stack is full. |
| **Stack Underflow** | Trying to POP when the stack is empty. |

## 6. Visual Learning 🎨

### 📊 Diagram 1: Memory Stack Operation (Downward Growth)

> **Stack Structure in Main Memory**
> 
> ```
>   Memory Layout:              Stack Operations:
>   
>   HIGH ADDRESS               ┌──────────────────┐
>   0xFFFF  ┌─────────┐        │  STACK GROWS     │
>           │  Empty  │        │    DOWNWARD      │
>           │  Space  │        │       ↓          │
>           │         │        └──────────────────┘
>   0x2004  ├─────────┤
>           │  Data C │ ◄── TOS (Top of Stack)
>   0x2003  ├─────────┤      SP = 0x2004
>           │  Data B │
>   0x2002  ├─────────┤
>           │  Data A │
>   0x2001  ├─────────┤
>           │ (Base)  │
>   0x2000  └─────────┘
>           
>   LOW ADDRESS
>   
>   Stack Pointer (SP): Points to current TOS
>   Grows DOWN: Address decreases with PUSH
>   Grows UP: Address increases with POP
> ```

---

### 🔄 Flowchart 1: PUSH Operation (Downward-Growing Stack)

```
┌─────────────────────────────────────┐
│  START: PUSH(Data) to Stack         │
└──────────────┬──────────────────────┘
               │
               ▼
        ┌──────────────┐
        │ Check Stack  │
        │   Full?      │
        └──┬────────┬──┘
      YES  │        │  NO
           ▼        ▼
    ┌──────────┐   ┌──────────────────────┐
    │  STACK   │   │ Step 1: Decrement SP │
    │ OVERFLOW │   │ SP ← SP - 1          │
    │  ERROR!  │   │ (Move to next slot)  │
    │   ABORT  │   └──────────┬───────────┘
    └──────────┘              │
                              ▼
                   ┌──────────────────────┐
                   │ Step 2: Store Data   │
                   │ M[SP] ← Data         │
                   │ (Write to memory)    │
                   └──────────┬───────────┘
                              │
                              ▼
                   ┌──────────────────────┐
                   │  END: Push Success   │
                   │  TOS = new data      │
                   └──────────────────────┘

Visual Example:
Before PUSH(99):        After PUSH(99):
SP = 0x2004            SP = 0x2003
┌─────────┐            ┌─────────┐
│    55   │ ◄── SP     │    99   │ ◄── SP (New)
├─────────┤            ├─────────┤
│    42   │            │    55   │
├─────────┤            ├─────────┤
│    10   │            │    42   │
└─────────┘            └─────────┘
```

---

### 🔄 Flowchart 2: POP Operation (Downward-Growing Stack)

```
┌─────────────────────────────────────┐
│  START: POP() from Stack            │
└──────────────┬──────────────────────┘
               │
               ▼
        ┌──────────────┐
        │ Check Stack  │
        │   Empty?     │
        └──┬────────┬──┘
      YES  │        │  NO
           ▼        ▼
    ┌──────────┐   ┌──────────────────────┐
    │  STACK   │   │ Step 1: Read Data    │
    │UNDERFLOW │   │ Data ← M[SP]         │
    │  ERROR!  │   │ (Read from memory)   │
    │   ABORT  │   └──────────┬───────────┘
    └──────────┘              │
                              ▼
                   ┌──────────────────────┐
                   │ Step 2: Increment SP │
                   │ SP ← SP + 1          │
                   │ (Move back up)       │
                   └──────────┬───────────┘
                              │
                              ▼
                   ┌──────────────────────┐
                   │  END: Pop Success    │
                   │  Return Data         │
                   └──────────────────────┘

Visual Example:
Before POP():          After POP():
SP = 0x2003           SP = 0x2004
┌─────────┐           ┌─────────┐
│    99   │ ◄── SP    │    55   │ ◄── SP (New)
├─────────┤           ├─────────┤
│    55   │           │    42   │
├─────────┤           ├─────────┤
│    42   │           │    10   │
└─────────┘           └─────────┘
Return value: 99
```

---

### 📊 Diagram 2: Register Stack Organization

> **Hardware Stack Using Dedicated Registers**
> 
> ```
>                    ┌─────────────────────────┐
>                    │   STACK POINTER (SP)    │
>                    │   Current Value: 3      │
>                    └────────────┬────────────┘
>                                 │
>          ┌──────────────────────┴──────────────────────┐
>          │         Decoder (3-to-8)                    │
>          │         Enables one register                │
>          └──┬────┬────┬────┬────┬────┬────┬────┬──────┘
>             │    │    │    │    │    │    │    │
>   ┌─────────▼────▼────▼────▼────▼────▼────▼────▼──────┐
>   │              REGISTER STACK                        │
>   │                                                     │
>   │   R0  │  Empty  │  ◄── Bottom (Index 0)           │
>   │   R1  │    10   │                                  │
>   │   R2  │    25   │                                  │
>   │   R3  │    42   │  ◄── TOS (SP points here)       │
>   │   R4  │  Empty  │                                  │
>   │   R5  │  Empty  │                                  │
>   │   R6  │  Empty  │                                  │
>   │   R7  │  Empty  │  ◄── Top (Index 7, Limit)       │
>   │                                                     │
>   │   Status Flags:                                    │
>   │   • FULL  = 0 (Not full, R4-R7 empty)             │
>   │   • EMPTY = 0 (Not empty, R1-R3 occupied)         │
>   └─────────────────────────────────────────────────────┘
> 
>   PUSH Operation:
>   1. Check FULL flag
>   2. SP ← SP + 1  (Increment for upward growth)
>   3. R[SP] ← Data
>   
>   POP Operation:
>   1. Check EMPTY flag
>   2. Data ← R[SP]
>   3. SP ← SP - 1
> ```

---

### 📊 Comparison Table: Register Stack vs Memory Stack

| Feature | 🔵 Register Stack | 🟢 Memory Stack |
|:--------|:------------------|:----------------|
| **Location** | Dedicated CPU registers | Main RAM |
| **Size** | Small (8-64 entries) | Large (KB-MB) |
| **Speed** | ⚡ Very Fast (1 cycle) | 🐢 Slower (multiple cycles) |
| **Cost** | 💰💰💰 Expensive | 💰 Cheap |
| **Growth Direction** | Usually UP (↑) | Usually DOWN (↓) |
| **Access Time** | 0 wait states | 10-100 ns wait |
| **Overflow Check** | Hardware flag (FULL) | Software check |
| **Use Case** | Critical operations, ISR | Function calls, recursion |
| **Example** | x87 FPU stack | System stack (ESP/RSP) |

---

### 🔄 Application: Reverse Polish Notation (RPN)

> **Stack-Based Expression Evaluation**

**Example: Evaluate `(5 + 3) × 2`**

**Step-by-Step:**

| Step | Token | Action | Stack State | Description |
|:----:|:-----:|:-------|:-----------:|:------------|
| 1 | `5` | PUSH 5 | `[5]` | Push operand |
| 2 | `3` | PUSH 3 | `[5, 3]` | Push operand |
| 3 | `+` | POP, POP, ADD, PUSH | `[8]` | 5+3=8, push result |
| 4 | `2` | PUSH 2 | `[8, 2]` | Push operand |
| 5 | `×` | POP, POP, MUL, PUSH | `[16]` | 8×2=16, push result |
| 6 | END | POP | `[]` | Final answer: 16 |

**Visual Representation:**

```
Infix:    (5 + 3) × 2
Postfix:   5 3 + 2 ×

Stack Evolution:
        │    │    │    │    │    │    │
PUSH 5: │ 5  │    │    │    │    │    │
PUSH 3: │ 5  │ 5  │    │    │    │    │
        │ 3  │ 3  │    │    │    │    │
ADD:    │    │ 8  │ 8  │ 8  │    │    │
PUSH 2: │    │    │ 2  │ 2  │    │    │
MUL:    │    │    │    │ 16 │ 16 │    │
RESULT: │    │    │    │    │    │DONE│
        └────┴────┴────┴────┴────┴────┘
```

---

### ⚠️ Stack Error Conditions

**Stack Overflow:**
```
┌────────────────────────────────────┐
│ CONDITION: SP exceeds maximum      │
│ CAUSE: Too many PUSH operations    │
│ EFFECT: Data loss, crash          │
│ PREVENTION: Check FULL flag        │
└────────────────────────────────────┘

Register Stack:  SP > 7  (if 8 registers)
Memory Stack:    SP < Stack_Base_Address
```

**Stack Underflow:**
```
┌────────────────────────────────────┐
│ CONDITION: SP below minimum        │
│ CAUSE: POP on empty stack          │
│ EFFECT: Invalid data read          │
│ PREVENTION: Check EMPTY flag       │
└────────────────────────────────────┘

Register Stack:  SP < 0
Memory Stack:    SP > Stack_Limit_Address
```

---

### 💡 RTL Notation Summary

| Operation | Register Stack | Memory Stack (↓) |
|:----------|:---------------|:-----------------|
| **PUSH** | `SP ← SP + 1`<br>`R[SP] ← Data` | `SP ← SP - 1`<br>`M[SP] ← Data` |
| **POP** | `Data ← R[SP]`<br>`SP ← SP - 1` | `Data ← M[SP]`<br>`SP ← SP + 1` |
| **Check Full** | `IF (SP == MAX)` | `IF (SP == BASE)` |
| **Check Empty** | `IF (SP == -1)` | `IF (SP == LIMIT)` |

---

### 🎯 Common Stack Applications

| Application | Description | Stack Type |
|:------------|:------------|:-----------|
| **Function Calls** | Save return address & parameters | Memory Stack |
| **Local Variables** | Allocate temporary storage | Memory Stack |
| **Interrupt Handling** | Save CPU state (PC, PSW) | Both |
| **Expression Evaluation** | RPN calculators, compilers | Register Stack |
| **Recursion** | Nested function calls | Memory Stack |
| **Undo/Redo** | Action history in apps | Memory Stack |

## 7. Working / Operation (Memory Stack)
*   **PUSH R1:**
    1.  `SP ← SP - 1` (Move pointer to new empty slot).
    2.  `M[SP] ← R1` (Store data).
*   **POP R1:**
    1.  `R1 ← M[SP]` (Retrieve data).
    2.  `SP ← SP + 1` (Move pointer back).

## 8. Examples
*   **Reverse Polish Notation (RPN):**
    *   Infix: `(A + B) * C`
    *   Postfix (Stack): `A B + C *`
    *   **Execution:** Push A, Push B, Add (Pop A, B, push Result), Push C, Multiply.

## 9. Lecturer Notes
*   **Crucial Distinction:** In many architectures (like x86), the stack grows **down** (High Address to Low Address). So PUSH **decrements** the SP. In a Register Stack, it often grows **up** (increments). Always clarify the direction.
*   **Why use it?** Stacks are essential for **Function Calls** and **Interrupt Handling** (saving the state).

## 10. Exam-Oriented Highlights
*   **Q:** What happens to the SP during a PUSH operation on a downward-growing stack? **A:** It is decremented.
*   **Q:** What is a zero-address instruction? **A:** An instruction that uses the stack (e.g., `ADD`), implying operands are the top two items.

## 11. Summary
Stacks (LIFO) are critical for nested subroutine calls and expression evaluation. They can be built using fast dedicated **registers** or flexible **memory** regions. The **SP** (Stack Pointer) is the key register managing access.
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 08: General Register Organization](Chapter_08_General_Register_Organization.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 10: Addressing Modes ➡️](Chapter_10_Addressing_Modes.md)

</div>
