# Chapter 06: Memory Transfer

## 1. Chapter Objective
To define how the processor reads from and writes to the memory unit using Address and Data registers, expressed in RTL.

## 2. Syllabus Coverage
*   **Topic:** Memory transfer (Read and Write operations).
*   **Module:** 02 (Data Transfer and Processor Organization).

## 3. Conceptual Introduction
Memory Transfer is the process of moving data between the **Memory Unit** and the **CPU Registers**.
*   **Constraint:** The CPU cannot just say "Get data". It must specify "Where" (Address) and "What to do" (Read/Write).

## 4. Core Theory Explanation
Two main registers facilitate memory access:
1.  **MAR (Memory Address Register) / AR:** Holds the address of the memory location.
2.  **MDR (Memory Data Register) / DR:** Holds the data being written to or read from memory.

### A. Memory Read Operation
*   **Goal:** Retrieve data from Memory into CPU.
*   **RTL:** `DR ← M[AR]`
*   **Explanation:** Transfer the content of the memory word `M` at address `AR` into register `DR`.
*   **Steps:**
    1.  Place Address in AR.
    2.  Assert **Read** control signal.
    3.  Memory places data on the bus.
    4.  DR loads data from the bus [web:44][web:55].

### B. Memory Write Operation
*   **Goal:** Store CPU data into Memory.
*   **RTL:** `M[AR] ← DR`
*   **Explanation:** Transfer content of `DR` into memory location `M` specified by `AR`.
*   **Steps:**
    1.  Place Address in AR.
    2.  Place Data in DR.
    3.  Assert **Write** control signal.
    4.  Memory stores the data [web:44].

## 5. Definitions & Key Terminology
| Term | Definition |
| :--- | :--- |
| **M[AR]** | Symbolic representation of "Memory word at address stored in AR". |
| **Volatile** | Data is lost when power is cut (RAM). |
| **Access Time** | Time taken to complete a Read/Write operation. |

## 6. Visual Learning 🎨

### 🔄 Flowchart 1: Memory Read Cycle

```
    ┌─────────────────────────────────────┐
    │  START: Read from Memory            │
    └──────────────┬──────────────────────┘
                   │
                   ▼
    ┌──────────────────────────────────────┐
    │ ① CPU loads Address into AR          │
    │    AR ← 0x1A4F (Example address)     │
    └──────────────┬───────────────────────┘
                   │
                   ▼
    ┌──────────────────────────────────────┐
    │ ② CPU places Address on Address Bus  │
    │    Address Bus ← AR                  │
    └──────────────┬───────────────────────┘
                   │
                   ▼
    ┌──────────────────────────────────────┐
    │ ③ CPU asserts READ control signal    │
    │    Control Line: READ = 1            │
    └──────────────┬───────────────────────┘
                   │
                   ▼
    ┌──────────────────────────────────────┐
    │ ④ Wait for Memory Access Time        │
    │    (Typically 10-100 ns for RAM)     │
    └──────────────┬───────────────────────┘
                   │
                   ▼
    ┌──────────────────────────────────────┐
    │ ⑤ Memory places Data on Data Bus     │
    │    Data Bus ← M[0x1A4F]              │
    └──────────────┬───────────────────────┘
                   │
                   ▼
    ┌──────────────────────────────────────┐
    │ ⑥ CPU reads Data into DR             │
    │    DR ← Data Bus                     │
    │    RTL: DR ← M[AR] ✅                │
    └──────────────┬───────────────────────┘
                   │
                   ▼
    ┌──────────────────────────────────────┐
    │  END: Data successfully read         │
    └──────────────────────────────────────┘
```

---

### 🔄 Flowchart 2: Memory Write Cycle

```
    ┌─────────────────────────────────────┐
    │  START: Write to Memory             │
    └──────────────┬──────────────────────┘
                   │
                   ▼
    ┌──────────────────────────────────────┐
    │ ① CPU loads Address into AR          │
    │    AR ← 0x2B8C (Target address)      │
    └──────────────┬───────────────────────┘
                   │
                   ▼
    ┌──────────────────────────────────────┐
    │ ② CPU loads Data into DR             │
    │    DR ← 0xABCD (Data to write)       │
    └──────────────┬───────────────────────┘
                   │
                   ▼
    ┌──────────────────────────────────────┐
    │ ③ CPU places Address on Address Bus  │
    │    Address Bus ← AR                  │
    └──────────────┬───────────────────────┘
                   │
                   ▼
    ┌──────────────────────────────────────┐
    │ ④ CPU places Data on Data Bus        │
    │    Data Bus ← DR                     │
    └──────────────┬───────────────────────┘
                   │
                   ▼
    ┌──────────────────────────────────────┐
    │ ⑤ CPU asserts WRITE control signal   │
    │    Control Line: WRITE = 1           │
    └──────────────┬───────────────────────┘
                   │
                   ▼
    ┌──────────────────────────────────────┐
    │ ⑥ Wait for Memory Write Time         │
    │    (Memory stores the data)          │
    └──────────────┬───────────────────────┘
                   │
                   ▼
    ┌──────────────────────────────────────┐
    │ ⑦ Memory stores Data at Address      │
    │    M[0x2B8C] ← 0xABCD                │
    │    RTL: M[AR] ← DR ✅                │
    └──────────────┬───────────────────────┘
                   │
                   ▼
    ┌──────────────────────────────────────┐
    │  END: Data successfully written      │
    └──────────────────────────────────────┘
```

---

### 📊 Diagram: Memory Interface Architecture

> **CPU-Memory Communication System**
> 
> ```
>                     ┌──────────────────────┐
>                     │         CPU          │
>                     │                      │
>                     │  ┌────┐    ┌────┐   │
>                     │  │ AR │    │ DR │   │
>                     │  └─┬──┘    └─┬──┘   │
>                     └────┼─────────┼───────┘
>                          │         │
>          ┌───────────────┼─────────┼──────────────┐
>          │               │         │              │
>          │    Address    │         │   Data       │
>          │      Bus      │         │    Bus       │
>          │   (n lines)   │         │ (m lines)    │
>          │               │         │              │
>          │               ▼         ▼              │
>          │         ┌─────────────────┐            │
>          │         │     Address     │            │
>          │         │     Decoder     │            │
>          │         └────────┬────────┘            │
>          │                  │                     │
>          │         ┌────────▼────────┐            │
>          │         │  Memory Array   │            │
>          │         │  ┌───┬───┬───┐  │            │
>          │         │  │000│001│002│  │            │
>          │         │  ├───┼───┼───┤  │            │
>          │         │  │003│004│005│  │            │
>          │         │  ├───┼───┼───┤  │            │
>          │         │  │ . │ . │ . │  │            │
>          │         │  └───┴───┴───┘  │            │
>          │         │   2ⁿ locations  │            │
>          │         │   m bits each   │            │
>          │         └─────────────────┘            │
>          │                  ▲                     │
>          │       Control    │                     │
>          │       Signals    │                     │
>          └──────────────────┼─────────────────────┘
>                             │
>                    ┌────────┴────────┐
>                    │  READ / WRITE   │
>                    │  (Control Bus)  │
>                    └─────────────────┘
> ```

**🔑 Interface Components:**

| Component | Lines/Bits | Direction | Function |
|:----------|:----------:|:---------:|:---------|
| **📍 Address Bus** | n lines | CPU → Memory | Specifies memory location |
| **📦 Data Bus** | m lines | CPU ↔ Memory | Transfers data bidirectionally |
| **🎛️ Control Signals** | 2-3 lines | CPU → Memory | READ, WRITE, Enable |
| **🗂️ AR (Address Reg)** | n bits | CPU Internal | Holds target address |
| **💾 DR (Data Reg)** | m bits | CPU Internal | Holds data being transferred |

**📐 Memory Capacity Formula:**
```
Total Memory = 2ⁿ locations × m bits per location
             = 2ⁿ words (where each word = m bits)
```

**Example**: 
- Address Bus: 16 lines (n=16)
- Data Bus: 8 lines (m=8)
- Capacity: 2¹⁶ × 8 bits = 65,536 bytes = 64 KB

---

### 📝 RTL Operations Summary

| Operation | RTL Notation | Meaning | Data Flow |
|:----------|:-------------|:--------|:----------|
| **Memory Read** | `DR ← M[AR]` | Copy memory content to DR | Memory → CPU |
| **Memory Write** | `M[AR] ← DR` | Copy DR content to memory | CPU → Memory |
| **Indirect Read** | `DR ← M[M[AR]]` | Read from address stored at AR | Memory → Memory → CPU |
| **Indexed Read** | `DR ← M[AR + IX]` | Read from (base + index) | Memory → CPU |

---

### ⏱️ Timing Diagram: Memory Read Operation

```
Clock    ___┌──┐___┌──┐___┌──┐___┌──┐___

Address  ────────X==VALID ADDRESS==X────
Bus              

READ     ________┌────────────────┐_____
Signal           

Data     ────────────────X==VALID==X────
Bus                  (Wait Time)

State    [IDLE][ADDR][WAIT][READ][IDLE]
         
         T0    T1    T2    T3    T4
```

**Timeline Explanation:**

| Time | State | Action |
|:----:|:-----:|:-------|
| **T0** | Idle | System waiting |
| **T1** | Address | AR → Address Bus |
| **T2** | Wait | READ signal HIGH, Memory access delay |
| **T3** | Read | Data Bus ← Memory, DR ← Data Bus |
| **T4** | Idle | Operation complete |

---

### 💡 Memory Access Examples

> **Example 1: Instruction Fetch**
> ```
> RTL: IR ← M[PC]
> 
> Translation:
> - Read memory at address stored in Program Counter
> - Load instruction into Instruction Register
> ```

> **Example 2: Data Load**
> ```
> RTL: R1 ← M[100]
> 
> Translation:
> - AR ← 100
> - DR ← M[AR]
> - R1 ← DR
> ```

> **Example 3: Data Store**
> ```
> RTL: M[250] ← R2
> 
> Translation:
> - AR ← 250
> - DR ← R2
> - M[AR] ← DR
> ```

**🎯 Memory Array Notation:**
- `M` = Memory array (entire memory)
- `[AR]` = Index/subscript (specific address)
- `M[AR]` = Content at address AR
- ⚠️ **Never** write just `M ← R1` (must specify address!)

## 7. Working / Operation
*   **Scenario:** Reading instruction at address 200.
    1.  `AR ← 200`
    2.  `READ Signal = 1`
    3.  Wait for memory access time.
    4.  `DR ← M[200]` (Content at 200 is now in DR).

## 8. Examples
*   **Fetch Phase of Instruction Cycle:** `IR ← M[PC]` (Read instruction pointed by Program Counter into Instruction Register).

## 9. Lecturer Notes
*   **Common Mistake:** Students often write `M ← R1`. Correct them: Memory is huge; you must specify the address, so `M[AR] ← R1` is the only valid syntax.
*   **Analogy:**
    *   **AR:** Post box number.
    *   **DR:** The letter inside.
    *   **Read:** Taking the letter out.
    *   **Write:** Putting a new letter in.

## 10. Exam-Oriented Highlights
*   **RTL Syntax:** Always use square brackets `[...]` to denote memory access. `M` is the array, `AR` is the index.
*   **Q:** Why is AR needed? **A:** Memory devices have a dedicated address port that must be stable during the entire read/write cycle.

## 11. Summary
Memory transfer relies on the **Address Register (AR)** to point to the location and the **Data Register (DR)** to hold the value. The two fundamental operations are **Read** (`DR ← M[AR]`) and **Write** (`M[AR] ← DR`).
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 05: Register and Bus Transfer](Chapter_05_Register_and_Bus_Transfer.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 07: Processor Organization ➡️](Chapter_07_Processor_Organization.md)

</div>
