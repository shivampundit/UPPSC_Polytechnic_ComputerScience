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

## 6. Visual Learning

**FLOWCHART: Memory Read Cycle**
Start → CPU puts Address on Address Bus → CPU activates READ signal → Memory puts Data on Data Bus → CPU reads Data into DR → End

**DIAGRAM DESCRIPTION: Memory Interface**
*   **Block:** Memory Unit (Rectangular box).
*   **Inputs:** Address Lines (from AR), Data Input Lines (from Bus/DR), Control Inputs (Read, Write).
*   **Output:** Data Output Lines (to Bus/DR).
*   **Connection:** AR connects to Address input; Data bus connects bi-directionally to Data pins.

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
