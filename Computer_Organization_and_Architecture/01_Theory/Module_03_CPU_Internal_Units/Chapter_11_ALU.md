# Chapter 11: Arithmetic and Logic Unit (ALU)

## 1. Chapter Objective
To understand the internal structure, functional blocks, and operation of the Arithmetic and Logic Unit (ALU), the computational heart of the CPU.

## 2. Syllabus Coverage
*   **Topic:** Arithmetic and Logic Unit.
*   **Module:** 03 (CPU Internal Units).

## 3. Conceptual Introduction
The ALU is the digital circuit responsible for performing all integer arithmetic and bitwise logic operations.
*   **The "Worker" Analogy:** If the Control Unit is the manager, the ALU is the worker on the assembly line who actually cuts, welds, and assembles the product (data) [web:61].

## 4. Core Theory Explanation
The ALU is typically a **Combinational Circuit** (outputs depend only on current inputs), though it may contain status registers (flags).

### A. Functional Blocks
1.  **Arithmetic Circuit:**
    *   Constructed using Full Adders.
    *   Performs: Addition, Subtraction (using 2's complement), Increment, Decrement.
2.  **Logic Circuit:**
    *   Constructed using Logic Gates (AND, OR, XOR, NOT).
    *   Performs: Bitwise operations, Comparisons, Masking.
3.  **Selection Logic (MUX):**
    *   A Multiplexer selects whether the result comes from the Arithmetic section or the Logic section based on the **Opcode** [web:64][web:70].

### B. Input/Output Signals
*   **Data Inputs:** Two operands (A and B).
*   **Control Inputs:**
    *   **Mode Select ($S_2$):** Arithmetic vs. Logic.
    *   **Function Select ($S_1, S_0$):** Specific operation (e.g., Add vs. Subtract).
    *   **Carry-In ($C_{in}$):** For arithmetic chains.
*   **Outputs:**
    *   **Result (F):** The computed data.
    *   **Status Flags:** Zero (Z), Carry (C), Sign (S), Overflow (V) [web:60][web:67].

## 5. Definitions & Key Terminology
| Term | Definition |
| :--- | :--- |
| **Combinational Circuit** | A digital logic circuit where the output is a pure function of the current inputs (no memory). |
| **Status Register (PSW)** | A register that stores "flags" indicating the outcome of the last ALU operation (e.g., did the result equal zero?). |
| **Ripple Carry Adder** | A simple adder where the carry "ripples" from LSB to MSB (slow). |

## 6. Visual Learning

**DIAGRAM DESCRIPTION: 1-Bit ALU Slice**
*   **Inputs:** Bits $A_i$ and $B_i$.
*   **Components:**
    *   One **Full Adder** (for Arithmetic).
    *   Logic Gates: **AND, OR, XOR, NOT**.
    *   **4x1 MUX**.
*   **Connections:** All logic gate outputs and the Adder sum connect to the MUX inputs.
*   **Control:** Select lines connect to MUX to pick one output.
*   **Output:** $F_i$ (Result bit).

**TABLE: ALU Operation Truth Table (Sample)**
| Mode (M) | Select (S1 S0) | Operation | Function |
| :--- | :---: | :--- | :--- |
| 0 (Logic) | 00 | AND | $F = A \land B$ |
| 0 (Logic) | 01 | OR | $F = A \lor B$ |
| 1 (Arith) | 00 | ADD | $F = A + B$ |
| 1 (Arith) | 01 | SUB | $F = A + \bar{B} + 1$ |

## 7. Working / Operation
**Scenario:** Subtract 5 from 8 (`8 - 5`).
1.  **Inputs:** $A = 1000$ (8), $B = 0101$ (5).
2.  **Control:** ALU receives "Subtract" code.
3.  **Process:**
    *   Inverts B ($0101 \rightarrow 1010$).
    *   Adds 1 (Carry-in) for 2's complement.
    *   Adds A + (2's Comp B).
4.  **Output:** Result `0011` (3). Flag `Carry=1` (indicating no borrow needed).

## 8. Examples
*   **Logic Operation:** `Masking` uses AND to clear specific bits (e.g., `A AND 00001111` keeps only the lower 4 bits).

## 9. Lecturer Notes
*   **Complexity:** Start with a simple 1-bit ALU design (1 adder + 1 AND gate + MUX) and explain how 32 of these are chained together to make a 32-bit ALU.
*   **Lookahead Carry:** Briefly mention that real ALUs don't use Ripple Carry (too slow); they use **Carry Lookahead Generators** for speed.

## 10. Exam-Oriented Highlights
*   **Q:** What is the difference between Arithmetic Shift and Logical Shift? **A:** Arithmetic shift preserves the sign bit (useful for signed numbers); Logical shift fills with zeros.
*   **Q:** How does the ALU detect Overflow? **A:** If the Carry-In to the MSB $\neq$ Carry-Out from the MSB ($C_{in} \oplus C_{out}$).

## 11. Summary
The ALU combines arithmetic circuits (Adders) and logic gates behind a Multiplexer. Driven by control signals, it processes binary data and updates status flags used for decision-making (branching).
