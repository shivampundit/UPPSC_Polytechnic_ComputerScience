# Chapter 10: Addressing Modes

## 1. Chapter Objective
To classify and explain the different ways an instruction can specify the location of its operands (Addressing Modes), including effective address calculations.

## 2. Syllabus Coverage
*   **Topic:** Addressing modes.
*   **Module:** 02 (Data Transfer and Processor Organization).

## 3. Conceptual Introduction
An instruction consists of an **Opcode** (what to do) and an **Operand** (data). Addressing Modes are the "rules" for interpreting the Operand field.
*   **Why do we need them?** To give programmers flexibility (pointers, arrays, constants) and to reduce the number of bits required in an instruction.

## 4. Core Theory Explanation

### A. Basic Modes
1.  **Implied Mode:**
    *   Operand is specified implicitly (e.g., `CLA` - Clear Accumulator). No address needed.
2.  **Immediate Mode:**
    *   The operand is *in* the instruction itself.
    *   Example: `LOAD #5` (Load value 5).
    *   **Use:** Constants.
3.  **Register Mode:**
    *   Operand is in a CPU register.
    *   Example: `MOV R1, R2`.
    *   **Pros:** Very fast (no memory access).

### B. Memory Addressing Modes
4.  **Direct Mode (Absolute):**
    *   Instruction contains the memory address.
    *   Effective Address (EA) = Address Field.
    *   Example: `LOAD 500` (Load content of cell 500).
5.  **Indirect Mode:**
    *   Instruction contains an address that *points to* the actual address.
    *   EA = M[Address Field].
    *   **Use:** Pointers. **Cons:** Two memory accesses (Slow) [web:53][web:58].

### C. Displacement Modes (EA = Register + Offset)
6.  **Relative Addressing:**
    *   `EA = PC + Offset`.
    *   **Use:** Branching (loops, if-else) relative to current code position.
7.  **Indexed Addressing:**
    *   `EA = Index Register (IX) + Offset`.
    *   **Use:** Arrays (`A[i]`). IX acts as the counter `i` [web:48].
8.  **Base Register Addressing:**
    *   `EA = Base Register (BR) + Offset`.
    *   **Use:** Relocating programs in memory.

## 5. Definitions & Key Terminology
| Term | Definition |
| :--- | :--- |
| **Effective Address (EA)** | The final physical memory address of the operand after all calculations. |
| **Opcode** | The part of instruction specifying the operation (ADD, MOV). |
| **Program Counter (PC)** | Holds the address of the next instruction. |

## 6. Visual Learning 🎨

### 📊 Comprehensive Addressing Modes Summary Table

| Mode | 🎯 Algorithm | 💾 Memory Access | 🚀 Speed | 📝 Use Case | Example Instruction |
|:-----|:-------------|:----------------|:--------|:------------|:-------------------|
| **Immediate** | `Operand = Value` | 0 | ⚡⚡⚡ Fastest | Constants | `MOV R1, #5` |
| **Register** | `Operand = R[n]` | 0 | ⚡⚡⚡ Fastest | Loop counters | `ADD R1, R2` |
| **Direct** | `EA = Address` | 1 | ⚡⚡ Fast | Global variables | `LOAD 500` |
| **Indirect** | `EA = M[Address]` | 2 | ⚡ Slow | Pointers | `LOAD (500)` |
| **Relative** | `EA = PC + Offset` | 1 | ⚡⚡ Fast | Branching | `JMP +10` |
| **Indexed** | `EA = Base + IX` | 1 | ⚡⚡ Fast | Arrays | `LOAD 1000(IX)` |
| **Register Indirect** | `EA = R[n]` | 1 | ⚡⚡ Fast | Dynamic data | `LOAD (R3)` |
| **Base Register** | `EA = BR + Offset` | 1 | ⚡⚡ Fast | Relocation | `LOAD 50(BR)` |

---

### 🔍 Mode 1: Immediate Addressing

> **Operand is Part of Instruction**
> 
> ```
>   Instruction Format:
>   ┌──────────┬────────────────┐
>   │  Opcode  │  Operand Value │
>   │  (MOV)   │      #25       │
>   └──────────┴────────────────┘
>        ↓            ↓
>     Operation   Data is HERE!
>   
>   Execution: R1 ← 25 (directly)
>   
>   No memory access needed! ✅
> ```

**Example:**
```assembly
MOV R1, #100    ; Load constant 100 into R1
ADD R2, #5      ; Add immediate value 5 to R2
```

---

### 🔍 Mode 2: Register Addressing

> **Operand is in CPU Register**
> 
> ```
>   Instruction Format:
>   ┌──────────┬────────┬────────┐
>   │  Opcode  │  Reg1  │  Reg2  │
>   │   ADD    │   R1   │   R2   │
>   └──────────┴────────┴────────┘
>                  ↓        ↓
>             ┌─────────────────────┐
>             │   Register File     │
>             │  R1: 10   R2: 20    │
>             └─────────────────────┘
>                  ↓        ↓
>             Result: R1 ← R1 + R2 = 30
> ```

---

### 🔍 Mode 3: Direct Addressing

> **Address is in Instruction**
> 
> ```
>   Instruction:                Memory:
>   ┌──────────┬────────┐      ┌──────┬────────┐
>   │  Opcode  │  500   │      │ 500  │   42   │ ◄── Operand
>   │  LOAD    │ (Addr) │      ├──────┼────────┤
>   └──────────┴────┬───┘      │ 501  │   17   │
>                   │          └──────┴────────┘
>                   └─────────────►
>                    Direct access
>   
>   EA = 500
>   Operand = M[500] = 42
> ```

**Example:**
```assembly
LOAD 500      ; Load content of memory address 500
STORE 1024    ; Store to memory address 1024
```

---

### 🔍 Mode 4: Indirect Addressing

> **Address of Address is in Instruction (Pointer)**
> 
> ```
>   Instruction:              Memory:
>   ┌──────────┬────────┐    
>   │  Opcode  │  500   │    ┌──────┬────────┐
>   │  LOAD    │ @(Addr)│    │ 500  │  800   │ ◄── Pointer
>   └──────────┴────┬───┘    ├──────┼────────┤
>                   │         │ 501  │   ..   │
>                   └─────────┼──►   ├──────┬─┴───────┐
>                   Step 1:   │      │ 800  │   42    │ ◄── Operand
>                   Read 500  │      └──────┴─────────┘
>                             │              ▲
>                             └──────────────┘
>                                  Step 2: Read 800
>   
>   EA = M[500] = 800
>   Operand = M[800] = 42
> ```

**Visual Flow:**
```
Instruction(500) ──Step 1──► Memory[500] = 800
                            ──Step 2──► Memory[800] = 42 (Final)
```

**Example:**
```assembly
LOAD @500     ; Load from address pointed by location 500
              ; (Two memory accesses)
```

---

### 🔍 Mode 5: Relative Addressing (PC-Relative)

> **Address Relative to Program Counter**
> 
> ```
>   Current PC = 2000
>   
>   Instruction at 2000:
>   ┌──────────┬────────┐
>   │   JMP    │  +50   │
>   └──────────┴────────┘
>                  ↓
>         Offset (Signed)
>   
>   Calculation:
>   EA = PC + Offset
>   EA = 2000 + 50 = 2050
>   
>   Next instruction fetched from 2050
> ```

**Memory Map:**
```
    ┌──────────────────────┐
    │  2000: JMP +50       │ ◄── Current PC
    │  2001: ...           │
    │  ...                 │
    │  2050: Target Instr  │ ◄── Jump destination
    └──────────────────────┘
```

**Benefits:**
- ✅ Position-independent code (relocatable)
- ✅ Efficient for short jumps
- ✅ Smaller instruction size

---

### 🔍 Mode 6: Indexed Addressing

> **Address = Base + Index Register**
> 
> ```
>   Array Access Example:
>   
>   Instruction:
>   ┌──────────┬────────┬────────┐
>   │  LOAD    │ 1000   │  (IX)  │
>   └──────────┴────────┴────────┘
>        ↓        ↓         ↓
>     Opcode   Base    Index Reg
>   
>   Index Register (IX) = 3
>   
>   Calculation:
>   EA = Base + IX = 1000 + 3 = 1003
>   
>   Memory:
>   ┌──────┬─────────┐
>   │ 1000 │  Array[0]│
>   │ 1001 │  Array[1]│
>   │ 1002 │  Array[2]│
>   │ 1003 │  Array[3]│ ◄── Accessed element
>   │ 1004 │  Array[4]│
>   └──────┴─────────┘
> ```

**Loop Example:**
```assembly
MOV IX, #0          ; Initialize index
LOOP:
  LOAD 1000(IX)     ; Load Array[IX]
  ADD R1, R2        ; Process
  INC IX            ; IX++
  CMP IX, #10       ; Check limit
  JNZ LOOP          ; Continue if not done
```

---

### 🔍 Mode 7: Register Indirect Addressing

> **Address is in Register**
> 
> ```
>   Instruction:
>   ┌──────────┬────────┐
>   │  LOAD    │  (R3)  │
>   └──────────┴────────┘
>                  ↓
>            ┌──────────┐
>            │ R3: 750  │ ◄── Holds address
>            └────┬─────┘
>                 │
>                 ▼
>          Memory:
>          ┌──────┬────────┐
>          │ 750  │   99   │ ◄── Operand
>          └──────┴────────┘
>   
>   EA = R3 = 750
>   Operand = M[750] = 99
> ```

**Comparison with Indirect:**
| Feature | Register Indirect | Memory Indirect |
|:--------|:------------------|:----------------|
| Pointer stored in | Register | Memory |
| Speed | Fast (1 access) | Slow (2 accesses) |
| Flexibility | High | Very High |

---

### 🔍 Mode 8: Base Register Addressing

> **For Program Relocation**
> 
> ```
>   Base Register (BR) = 5000  (Start of program)
>   
>   Instruction:
>   ┌──────────┬────────┬────────┐
>   │  LOAD    │  +100  │  (BR)  │
>   └──────────┴────────┴────────┘
>                  ↓        ↓
>              Offset   Base Reg
>   
>   Calculation:
>   EA = BR + Offset = 5000 + 100 = 5100
>   
>   If program relocated to 8000:
>   BR = 8000
>   EA = 8000 + 100 = 8100 ✅
>   (Same offset, different base)
> ```

**Program Relocation:**
```
Original:                 Relocated:
┌──────────────┐         ┌──────────────┐
│ 5000: Start  │         │ 8000: Start  │
│ 5100: Data   │         │ 8100: Data   │
│ 5200: Code   │         │ 8200: Code   │
└──────────────┘         └──────────────┘
  BR = 5000               BR = 8000
  (All offsets same!)
```

---

### 📈 Performance Comparison Chart

```
Memory Accesses per Instruction:

Immediate       ▓░░░░░░░░░  0 (Fastest)
Register        ▓░░░░░░░░░  0 (Fastest)
Direct          ▓▓▓▓▓░░░░░  1
Relative        ▓▓▓▓▓░░░░░  1
Indexed         ▓▓▓▓▓░░░░░  1
Reg Indirect    ▓▓▓▓▓░░░░░  1
Base Register   ▓▓▓▓▓░░░░░  1
Indirect        ▓▓▓▓▓▓▓▓▓▓  2 (Slowest)

░ = No access    ▓ = Memory access required
```

---

### 💡 Application Examples

| Application | Best Mode | Reason |
|:------------|:----------|:-------|
| **Loop Counter** | Register | Fast, no memory access |
| **Array Element** | Indexed | Easy index calculation |
| **Linked List** | Register Indirect | Follow pointers |
| **Jump Table** | Indirect | Dynamic dispatch |
| **Function Call** | Relative | Position-independent |
| **Global Variable** | Direct | Fixed address |
| **Relocatable Code** | Base Register | Address independence |
| **Constant Value** | Immediate | No memory needed |

---

### 🔄 Real Example: Array Sum

```assembly
; Sum array of 10 elements starting at 2000
; Using Indexed Addressing

MOV R1, #0        ; Sum = 0
MOV IX, #0        ; Index = 0
MOV R3, #10       ; Count = 10

LOOP:
  LOAD 2000(IX)   ; Load Array[IX] using Indexed mode
  ADD R1, R2      ; Sum += Array[IX]
  INC IX          ; Index++
  DEC R3          ; Count--
  JNZ LOOP        ; Repeat if Count ≠ 0

; R1 now contains sum
```

## 7. Working / Operation
**Example: Array Access (Indexed Mode)**
*   Task: Access `Array[3]`. Base address is 1000.
*   `IX Register` = 3.
*   Instruction: `LOAD 1000(IX)`.
*   Calculation: `EA = 1000 + 3 = 1003`.
*   CPU fetches data from address 1003.

## 8. Examples
*   `ADD R1, #10` (Immediate: Add 10 to R1).
*   `JMP *R1` (Register Indirect: Jump to address stored in R1).

## 9. Lecturer Notes
*   **Teaching Trick:** Use the "Treasure Hunt" analogy.
    *   **Immediate:** The gold is in your hand.
    *   **Direct:** The map says "Go to Room 101".
    *   **Indirect:** The map says "Go to Room 101"; in Room 101, you find a note "Go to Room 202" (where the gold is).
*   **PC Relative:** Vital for understanding how code executes when loaded at different memory locations.

## 10. Exam-Oriented Highlights
*   **Q:** Which mode is fastest? **A:** Immediate or Register (0 memory access).
*   **Q:** Which mode is best for arrays? **A:** Indexed Addressing.
*   **Q:** Calculate EA for PC Relative if PC=200 and Offset=50. **A:** Fetch updates PC to 201 (or next instruction size), then 201+50=251. *Note: Always check if PC is updated before calculation.*

## 11. Summary
Addressing modes determine how the CPU locates data. Simple modes (**Immediate**, **Direct**) are easy but rigid. Advanced modes (**Indirect**, **Indexed**, **Relative**) allow complex data structures (arrays, pointers) and relocatable code but require **Effective Address** calculation.
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 09: Stack Organization](Chapter_09_Stack_Organization.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 11: ALU ➡️](../Module_03_CPU_Internal_Units/Chapter_11_ALU.md)

</div>
