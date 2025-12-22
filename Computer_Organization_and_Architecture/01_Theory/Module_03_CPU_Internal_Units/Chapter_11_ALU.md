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

## 6. Visual Learning 🎨

### 📊 Diagram 1: 1-Bit ALU Slice Architecture

> **Building Block for n-bit ALU**
> 
> ```
>   Inputs from Registers:
>   
>   Aᵢ (Bit i of operand A)    Bᵢ (Bit i of operand B)
>        │                            │
>        ├──────────┬─────────────────┤
>        │          │                 │
>        ▼          ▼                 ▼
>   ┌─────────┐  ┌─────────┐    ┌─────────┐
>   │   AND   │  │   OR    │    │   XOR   │
>   │  Gate   │  │  Gate   │    │  Gate   │
>   └────┬────┘  └────┬────┘    └────┬────┘
>        │            │              │
>        │            │              │  Cᵢₙ (Carry In)
>        │            │              │    │
>        │            │          ┌───▼────▼───┐
>        │            │          │    Full    │
>        │            │          │   Adder    │
>        │            │          │  (A+B+Cᵢₙ) │
>        │            │          └───┬────┬───┘
>        │            │              │    │
>        └────┬───────┴──────────┬───┘    │
>             │                  │     Cₒᵤₜ (Carry Out)
>             │    ┌─────────────┘        │
>             │    │                      ▼
>             ▼    ▼                    (To next slice)
>        ┌─────────────┐
>        │   4×1 MUX   │
>        │             │◄──── S₁S₀ (Select Lines)
>        │  00: AND    │      From Control
>        │  01: OR     │
>        │  10: ADD    │
>        │  11: XOR    │
>        └──────┬──────┘
>               │
>               ▼
>              Fᵢ (Result Bit i)
> 
>   Control Signals:
>   • Mode (M): 0=Logic, 1=Arithmetic
>   • Select (S₁S₀): Choose operation
> ```

---

### 🗂️ ALU Operation Truth Table (4-bit Example)

| Mode (M) | Select (S₁S₀) | Operation | Function | Formula | Example |
|:--------:|:-------------:|:----------|:---------|:--------|:--------|
| 0 | 00 | **AND** | Bitwise AND | F = A ∧ B | 1010 ∧ 1100 = 1000 |
| 0 | 01 | **OR** | Bitwise OR | F = A ∨ B | 1010 ∨ 1100 = 1110 |
| 0 | 10 | **XOR** | Bitwise XOR | F = A ⊕ B | 1010 ⊕ 1100 = 0110 |
| 0 | 11 | **NOT** | Complement | F = Ā | NOT 1010 = 0101 |
| 1 | 00 | **ADD** | Addition | F = A + B | 1010 + 0011 = 1101 |
| 1 | 01 | **SUB** | Subtraction | F = A + B̄ + 1 | 1010 - 0011 = 0111 |
| 1 | 10 | **INC** | Increment | F = A + 1 | 1010 + 1 = 1011 |
| 1 | 11 | **DEC** | Decrement | F = A - 1 | 1010 - 1 = 1001 |

---

### 📊 Diagram 2: Complete n-bit ALU Block Diagram

> **32-bit ALU Example**
> 
> ```
>   A[31:0] (32-bit Operand A)    B[31:0] (32-bit Operand B)
>        │                              │
>        └────────────┬─────────────────┘
>                     │
>          ┌──────────▼──────────┐
>          │                     │
>          │  ┌───────────────┐  │
>          │  │ Bit 31 (MSB)  │  │  ◄── Sign bit
>          │  ├───────────────┤  │
>          │  │ Bit 30        │  │
>          │  ├───────────────┤  │
>          │  │     ...       │  │
>          │  ├───────────────┤  │
>          │  │ Bit 1         │  │
>          │  ├───────────────┤  │
>          │  │ Bit 0 (LSB)   │  │
>          │  └───────────────┘  │
>          │                     │
>          │   ALU LOGIC ARRAY   │
>          │   (32 slices chained)│
>          │                     │
>          └──────────┬──────────┘
>                     │
>              ┌──────┴──────┐
>              │             │
>         Result[31:0]   Status Flags
>              │             │
>              │        ┌────┴────┐
>              │        │ Z: Zero │
>              │        │ C: Carry│
>              │        │ S: Sign │
>              │        │ V: Ovrfl│
>              ▼        └─────────┘
>        To Register
> 
>   Control Inputs:
>   • Mode Select (M): Logic/Arithmetic
>   • Function Select (S₁S₀): Specific operation
>   • Carry In (Cᵢₙ): For multi-precision
> ```

---

### 🎯 Status Flags Explanation

| Flag | Name | Condition | Meaning | Use Case |
|:----:|:-----|:----------|:--------|:---------|
| **Z** | Zero | Result == 0 | All bits are 0 | Test for equality (A-B=0?) |
| **C** | Carry | Carry out of MSB | Unsigned overflow | Detect unsigned overflow |
| **S** | Sign | MSB of result | Result is negative | Check sign of result |
| **V** | Overflow | Cᵢₙ(MSB) ⊕ Cₒᵤₜ(MSB) | Signed overflow | Detect signed overflow |
| **P** | Parity | XOR of all bits | Even/Odd parity | Error detection |

**Example: 8-bit Addition**
```
  0110 1010  (106)
+ 0001 0101  (+21)
───────────
  1000 0000  (128 unsigned, -128 signed)

Flags Set:
• Z = 0  (Result ≠ 0)
• C = 0  (No carry from bit 7)
• S = 1  (MSB = 1, negative if signed)
• V = 1  (Overflow: 106+21 > 127 max for signed)
```

---

### 🔄 Flowchart: ALU Operation Execution

```
┌─────────────────────────────────────┐
│  START: Execute ALU Operation       │
└──────────────┬──────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│ Step 1: Load Operands                │
│ • A ← Source Register 1              │
│ • B ← Source Register 2              │
└──────────────┬───────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│ Step 2: Decode Control Signals       │
│ • Mode (M): Arithmetic vs Logic      │
│ • Select (S): Specific operation     │
└──────────────┬───────────────────────┘
               │
               ▼
        ┌──────┴──────┐
        │  Mode = 0?  │
        └──┬────────┬──┘
      YES  │        │  NO
   (Logic) │        │  (Arithmetic)
           ▼        ▼
   ┌───────────┐  ┌───────────────┐
   │ Logic     │  │ Arithmetic    │
   │ Circuit   │  │ Circuit       │
   │ (Gates)   │  │ (Adders)      │
   └─────┬─────┘  └───────┬───────┘
         │                │
         └────────┬───────┘
                  ▼
      ┌──────────────────────┐
      │ Step 3: MUX Select   │
      │ Choose result based  │
      │ on S₁S₀ control      │
      └──────────┬───────────┘
                 │
                 ▼
      ┌──────────────────────┐
      │ Step 4: Update Flags │
      │ • Calculate Z, C, S  │
      │ • Calculate V, P     │
      └──────────┬───────────┘
                 │
                 ▼
      ┌──────────────────────┐
      │ Step 5: Store Result │
      │ F ← ALU Output       │
      │ PSW ← Status Flags   │
      └──────────────────────┘
```

---

### 💡 Example: Subtraction Using 2's Complement

**Problem**: Calculate `8 - 5` using 4-bit ALU

```
Step 1: Convert to binary
  A = 8  = 0100₂
  B = 5  = 0101₂

Step 2: Get 2's complement of B
  B̄ = NOT(0101) = 1010
  B̄ + 1 = 1010 + 1 = 1011

Step 3: Add A + (2's complement of B)
    0100  (A = 8)
  + 1011  (2's comp of B)
  ──────
  Cₒᵤₜ → 1 0011  (Result = 3)
         │   └── F = 0011 = 3 ✅
         └────── Carry out (discarded)

Step 4: Set Flags
  • Z = 0  (Result ≠ 0)
  • C = 1  (Carry out = 1, indicates NO borrow)
  • S = 0  (MSB = 0, positive)
  • V = 0  (No overflow: both inputs positive, result positive)

Final: 8 - 5 = 3 ✅
```

---

### 🔍 Diagram 3: Arithmetic Shift vs Logical Shift

> **Bit Manipulation Operations**
> 
> ```
> Original: 1011 0110
> 
> LOGICAL SHIFT LEFT (LSL):
>   1011 0110  << 1
>   ───────────────
>   0110 1100
>   └─► 0 filled
> 
> LOGICAL SHIFT RIGHT (LSR):
>   1011 0110  >> 1
>   ───────────────
>   0101 1011
>   0 ◄─┘ filled
> 
> ARITHMETIC SHIFT LEFT (ASL):
>   1011 0110  << 1  (Same as LSL)
>   ───────────────
>   0110 1100
>   
> ARITHMETIC SHIFT RIGHT (ASR):
>   1011 0110  >> 1  (Sign extend)
>   ───────────────
>   1101 1011
>   1 ◄─┘ Sign bit preserved!
> 
> ROTATE LEFT (ROL):
>   1011 0110
>   ───────────────
>   0110 1101
>   └──────────┘ MSB wraps to LSB
> 
> ROTATE RIGHT (ROR):
>   1011 0110
>   ───────────────
>   0101 1011
>   ┌──────────┘ LSB wraps to MSB
> ```

**Use Cases:**

| Operation | Use Case | Effect |
|:----------|:---------|:-------|
| **LSL** | Multiply by 2ⁿ | Each shift = ×2 |
| **LSR** | Divide by 2ⁿ (unsigned) | Each shift = ÷2 |
| **ASR** | Divide by 2ⁿ (signed) | Preserves sign |
| **ROL/ROR** | Bit manipulation, crypto | No data loss |

---

### 📈 ALU Performance Considerations

**Adder Architectures:**

| Type | Speed | Complexity | Description |
|:-----|:-----:|:----------:|:------------|
| **Ripple Carry** | 🐌 Slow | ⭐ Simple | Carry ripples through all bits |
| **Carry Lookahead** | 🚀 Fast | ⭐⭐⭐ Complex | Predicts carries in parallel |
| **Carry Select** | ⚡ Medium | ⭐⭐ Moderate | Precomputes both cases |
| **Carry Save** | ⚡⚡ Fast | ⭐⭐ Moderate | For multiple operands |

**Speed Comparison** (32-bit):
```
Ripple Carry:    ████████████████████  (32 gate delays)
Carry Lookahead: ████                  (4-5 gate delays) ✅
Carry Select:    ██████                (6-8 gate delays)
```

---

### 🎯 Common ALU Design: 74181

> **Classic 4-bit ALU IC**

**Features:**
- ✅ Performs 16 logical operations
- ✅ Performs 16 arithmetic operations
- ✅ Cascadable for larger widths
- ✅ Generates carry lookahead signals

**Pin Configuration:**
```
   A[3:0] ──┐            ┌── F[3:0]
   B[3:0] ──┤   74181    ├── Carry Out
 Select[3:0]─┤   4-bit    ├── A=B
      Mode ──┤    ALU     ├── Status
 Carry In ──┘            └── Flags
```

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
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 10: Addressing Modes](../Module_02_Data_Transfer_and_Processor_Organization/Chapter_10_Addressing_Modes.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 12: Control Unit ➡️](Chapter_12_Control_Unit.md)

</div>
