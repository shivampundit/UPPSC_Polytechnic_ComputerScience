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

## 6. Visual Learning

**TABLE: Addressing Modes Summary**
| Mode | Algorithm to find Operand | Memory Accesses | Use Case |
| :--- | :--- | :--- | :--- |
| **Immediate** | Operand = Value in instruction | 0 | Constants |
| **Register** | Operand = R[Register] | 0 | Loop counters |
| **Direct** | EA = Address | 1 | Global variables |
| **Indirect** | EA = M[Address] | 2 | Pointers |
| **Relative** | EA = PC + Offset | 1 | Branching |

**DIAGRAM DESCRIPTION: Indirect Addressing**
*   **Instruction Block:** Contains `[Opcode | 500]`.
*   **Memory at 500:** Contains `800`.
*   **Memory at 800:** Contains `Operand`.
*   **Arrow Path:** Instruction(500) → Memory(500) → gets "800" → Memory(800) → gets Operand.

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
