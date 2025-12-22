# Chapter 08: General Register Organization

## 1. Chapter Objective
To dive deeper into the hardware implementation of General Register Organization, specifically focusing on the Control Word and the ALU-Bus structure.

## 2. Syllabus Coverage
*   **Topic:** General registers organization.
*   **Module:** 02 (Data Transfer and Processor Organization).

## 3. Conceptual Introduction
In a CPU with 7, 16, or 32 registers, how do we control which two go to the ALU and where the result returns? We use a binary code called the **Control Word**.
*   **Analogy:** A conductor (Control Word) directing an orchestra, pointing at who plays (Source Registers) and who records (Destination Register).

## 4. Core Theory Explanation

### A. Hardware Components
To implement `R_dest ← R_src1 OP R_src2`:
1.  **Register File:** The set of registers (e.g., R1-R7).
2.  **MUX A (Source 1 Selector):** Selects first operand.
3.  **MUX B (Source 2 Selector):** Selects second operand.
4.  **ALU:** Performs operation (Add, Sub, etc.).
5.  **Decoder (Destination Selector):** Directs result to the correct register [web:46][web:56].

### B. The Control Word
The control signals are grouped into fields to form a **Control Word**.
*   **Format:** `[SELA] [SELB] [SELD] [OPR]`
    *   **SELA (3 bits):** Selects A source (e.g., 001 for R1).
    *   **SELB (3 bits):** Selects B source.
    *   **SELD (3 bits):** Selects Destination register.
    *   **OPR (4 or 5 bits):** Selects ALU operation (Add, XOR, Shift) [web:51].

## 5. Definitions & Key Terminology
| Term | Definition |
| :--- | :--- |
| **Control Word** | A binary string defining the complete operation for one clock cycle. |
| **SELA / SELB** | Select fields for the Multiplexers feeding the ALU. |
| **SELD** | Select field for the Decoder feeding the Register inputs. |

## 6. Visual Learning

## 6. Visual Learning 🎨

### 📊 Diagram: General Register Organization with Control Word

> **Complete Datapath with Control Word Specification**
> 
> ```
>   ┌─────────────────────────────────────────────────────────┐
>   │               CONTROL WORD (13-bit Example)             │
>   │  ┌────────┬────────┬────────┬──────────────────────┐   │
>   │  │  SELA  │  SELB  │  SELD  │        OPR           │   │
>   │  │ [3bit] │ [3bit] │ [3bit] │      [4 bits]        │   │
>   │  └───┬────┴───┬────┴───┬────┴───────┬──────────────┘   │
>   └──────┼────────┼────────┼────────────┼──────────────────┘
>          │        │        │            │
>          │        │        │            │
>   ┌──────▼────────▼────────▼────────────▼──────────────────┐
>   │                 REGISTER FILE                           │
>   │  ┌────┬────┬────┬────┬────┬────┬────┬────┐            │
>   │  │ R1 │ R2 │ R3 │ R4 │ R5 │ R6 │ R7 │ AC │            │
>   │  │ 8  │ 16 │ 32 │ 64 │ 00 │ FF │ 12 │ AB │  (Values)  │
>   │  └─┬──┴─┬──┴─┬──┴─┬──┴─┬──┴─┬──┴─┬──┴─┬──┘            │
>   └────┼────┼────┼────┼────┼────┼────┼────┼────────────────┘
>        │    │    │    │    │    │    │    │
>        └────┴────┴────┴────┴────┴────┴────┴────────┐
>                                                     │
>                            ┌────────────────────────┘
>                            │
>             ┌──────────────▼──────────────┐
>             │         BUS A               │
>             └──────────────┬──────────────┘
>                            │
>                      ┌─────▼──────┐
>                      │   MUX A    │
>                      │  (8×1)     │◄───── SELA [3 bits]
>                      │  Select    │
>                      │  Source A  │
>                      └─────┬──────┘
>                            │
>             ┌──────────────▼──────────────┐
>             │         BUS B               │
>             └──────────────┬──────────────┘
>                            │
>                      ┌─────▼──────┐
>                      │   MUX B    │
>                      │  (8×1)     │◄───── SELB [3 bits]
>                      │  Select    │
>                      │  Source B  │
>                      └──────┬─────┘
>                             │
>                   ┌─────────┴─────────┐
>                   │                   │
>             Input A               Input B
>                   │                   │
>                   └─────────┬─────────┘
>                             │
>                      ┌──────▼──────┐
>                      │     ALU     │◄───── OPR [4 bits]
>                      │  ┌────────┐ │
>                      │  │  ADD   │ │      Operations:
>                      │  │  SUB   │ │      0000: Transfer
>                      │  │  AND   │ │      0001: ADD
>                      │  │  OR    │ │      0010: SUB
>                      │  │  XOR   │ │      0011: AND
>                      │  │  ...   │ │      0100: OR
>                      │  └────────┘ │      ...
>                      └──────┬──────┘
>                             │
>                         Result
>                             │
>                      ┌──────▼──────┐
>                      │   DECODER   │
>                      │   (3-to-8)  │◄───── SELD [3 bits]
>                      │  Enables    │
>                      │  Load Line  │
>                      └──────┬──────┘
>                             │
>             ┌───────────────┴───────────────┐
>             │      Write Enable Lines       │
>             └───┬───┬───┬───┬───┬───┬───┬───┘
>                 │   │   │   │   │   │   │
>        ┌────────▼───▼───▼───▼───▼───▼───▼────────┐
>        │  R1   R2   R3   R4   R5   R6   R7   AC  │
>        │       (Updated with ALU Result)          │
>        └──────────────────────────────────────────┘
> ```

---

### 🗂️ Control Word Encoding Table

**Sample 3-bit Select Code (for 8 registers):**

| Binary Code | Decimal | Selected Register | Description |
|:-----------:|:-------:|:-----------------:|:------------|
| `000` | 0 | **Input** | External input port |
| `001` | 1 | **R1** | General Purpose Register 1 |
| `010` | 2 | **R2** | General Purpose Register 2 |
| `011` | 3 | **R3** | General Purpose Register 3 |
| `100` | 4 | **R4** | General Purpose Register 4 |
| `101` | 5 | **R5** | General Purpose Register 5 |
| `110` | 6 | **R6** | General Purpose Register 6 |
| `111` | 7 | **R7/AC** | Register 7 or Accumulator |

---

### 🎛️ ALU Operation Codes (OPR Field)

**Sample 4-bit Operation Encoding:**

| OPR Code | Operation | Symbol | Function | Example |
|:--------:|:----------|:------:|:---------|:--------|
| `0000` | Transfer A | `A` | Pass input A unchanged | `R1 ← R2` |
| `0001` | Increment A | `A+1` | Add 1 to input A | `R1 ← R2 + 1` |
| `0010` | ADD | `A+B` | Addition | `R1 ← R2 + R3` |
| `0011` | SUB | `A-B` | Subtraction (A + 2's comp B) | `R1 ← R2 - R3` |
| `0100` | Decrement A | `A-1` | Subtract 1 from A | `R1 ← R2 - 1` |
| `0101` | AND | `A∧B` | Bitwise AND | `R1 ← R2 AND R3` |
| `0110` | OR | `A∨B` | Bitwise OR | `R1 ← R2 OR R3` |
| `0111` | XOR | `A⊕B` | Bitwise XOR | `R1 ← R2 XOR R3` |
| `1000` | NOT A | `Ā` | Complement A | `R1 ← NOT R2` |
| `1001` | SHL | `A<<1` | Shift left | `R1 ← R2 << 1` |
| `1010` | SHR | `A>>1` | Shift right | `R1 ← R2 >> 1` |

---

### 🔄 Complete Operation Example: `R1 ← R2 - R3`

> **Control Word Breakdown**

```
┌─────────────────────────────────────────────────────┐
│ Instruction: R1 ← R2 - R3  (Subtract R3 from R2)   │
└─────────────────────────────────────────────────────┘

STEP 1: Encode Control Word
┌──────────┬──────────┬──────────┬──────────┐
│   SELA   │   SELB   │   SELD   │   OPR    │
├──────────┼──────────┼──────────┼──────────┤
│   010    │   011    │   001    │   0011   │
│   (R2)   │   (R3)   │   (R1)   │   (SUB)  │
└──────────┴──────────┴──────────┴──────────┘
         13-bit Control Word: 010 011 001 0011
```

**Execution Timeline:**

| Clock Phase | Activity | Details |
|:-----------:|:---------|:--------|
| **φ1** | **Select Sources** | MUX A selects R2 (value: 20)<br>MUX B selects R3 (value: 5) |
| **φ2** | **ALU Compute** | ALU receives A=20, B=5<br>Performs: 20 - 5 = 15 |
| **φ3** | **Write Result** | Decoder enables R1's load line<br>Result 15 written to R1 |

```
Before:                        After:
┌────┬────┬────┐              ┌────┬────┬────┐
│ R1 │ R2 │ R3 │              │ R1 │ R2 │ R3 │
├────┼────┼────┤              ├────┼────┼────┤
│ XX │ 20 │ 05 │     ──►      │ 15 │ 20 │ 05 │
└────┴────┴────┘              └────┴────┴────┘
   Don't care                    Updated!
```

---

### 📐 Control Word Size Calculation

**Formula:**
```
Control Word Size = SELA bits + SELB bits + SELD bits + OPR bits
```

**Examples:**

| Registers | ALU Ops | SELA | SELB | SELD | OPR | Total Bits |
|:---------:|:-------:|:----:|:----:|:----:|:---:|:----------:|
| 8 (2³) | 16 (2⁴) | 3 | 3 | 3 | 4 | **13 bits** |
| 16 (2⁴) | 32 (2⁵) | 4 | 4 | 4 | 5 | **17 bits** |
| 32 (2⁵) | 64 (2⁶) | 5 | 5 | 5 | 6 | **21 bits** |

**💡 Bit Width Rules:**
- Registers: `⌈log₂(n)⌉` bits where n = number of registers
- Operations: `⌈log₂(m)⌉` bits where m = number of ALU operations

---

### 🔄 Flowchart: Single Instruction Execution

```
        START
          │
          ▼
┌─────────────────────┐
│ Fetch Control Word  │
│ from Instruction    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Decode Fields:      │
│ • SELA → MUX A      │
│ • SELB → MUX B      │
│ • SELD → Decoder    │
│ • OPR  → ALU        │
└──────────┬──────────┘
           │
    ┌──────┴──────┐
    ▼             ▼
┌────────┐    ┌────────┐
│ MUX A  │    │ MUX B  │
│ Selects│    │ Selects│
│ Source │    │ Source │
└───┬────┘    └────┬───┘
    │              │
    └──────┬───────┘
           ▼
    ┌──────────────┐
    │  ALU Process │
    │  Operation   │
    └──────┬───────┘
           │
           ▼
    ┌──────────────┐
    │ Decoder      │
    │ Enables      │
    │ Destination  │
    └──────┬───────┘
           │
           ▼
    ┌──────────────┐
    │ Write Result │
    │ to Register  │
    └──────┬───────┘
           │
           ▼
         END
   (One Clock Cycle)
```

---

### 💡 Advantages of Control Word Approach

| Benefit | Description |
|:--------|:------------|
| **⚡ Speed** | All control signals generated in parallel |
| **🎯 Precision** | Exact specification of micro-operation |
| **🔄 Flexibility** | Easy to add new operations |
| **📊 Predictability** | Fixed timing, one cycle per operation |
| **🛠️ Simplicity** | No complex state machines needed |

## 7. Working / Operation
**Example:** Execute `R1 ← R2 - R3`
1.  **SELA:** Set to `010` (Select R2).
2.  **SELB:** Set to `011` (Select R3).
3.  **SELD:** Set to `001` (Select R1 as dest).
4.  **OPR:** Set to `00101` (Code for SUB).
5.  **Result:** The hardware routes R2 and R3 to ALU, ALU subtracts, result loops back to R1.

## 8. Examples
*   **Micro-operation:** `R1 ← R2` (Transfer).
    *   SELA = R2, SELB = 0 (or don't care), SELD = R1, OPR = PASS/Transfer A.

## 9. Lecturer Notes
*   **Key Concept:** Emphasize that **one clock pulse** triggers this entire loop. The data flows out of registers, through the ALU, and back into a register in a single cycle.
*   **Math:** If there are 8 registers ($2^3$), we need 3 bits for selection. If 16 registers ($2^4$), we need 4 bits.

## 10. Exam-Oriented Highlights
*   **Q:** What is the size of the control word for a CPU with 8 registers and 14 ALU operations? **A:** 3 bits (SELA) + 3 bits (SELB) + 3 bits (SELD) + 4 bits (OPR) = **13 bits**.
*   **Q:** How do we select the "Input" unit? **A:** usually assigned to code `000` in the MUX.

## 11. Summary
General Register Organization is managed by a **Control Word** that simultaneously configures the source MUXes, the ALU function, and the destination Decoder, allowing complex arithmetic operations in a single clock cycle.
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 07: Processor Organization](Chapter_07_Processor_Organization.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 09: Stack Organization ➡️](Chapter_09_Stack_Organization.md)

</div>
