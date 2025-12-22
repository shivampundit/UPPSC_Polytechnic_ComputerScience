# Chapter 05: Register and Bus Transfer

## 1. Chapter Objective
To understand how binary information moves between registers via a common bus using Register Transfer Language (RTL) and hardware mechanisms like Multiplexers and Three-State Buffers.

## 2. Syllabus Coverage
*   **Topic:** Register, bus and memory transfer.
*   **Module:** 02 (Data Transfer and Processor Organization).

## 3. Conceptual Introduction
A computer consists of many registers (R1, R2, etc.). To connect them all to each other physically (Point-to-Point) is expensive. Instead, we use a **Common Bus System**.
*   **Analogy:** Instead of building a private road between every house (Register), we build one main highway (Bus) that everyone shares to travel (Transfer data).

## 4. Core Theory Explanation

### A. Register Transfer Language (RTL)
A symbolic notation used to describe micro-operations.
*   **Notation:** `R2 ← R1`
*   **Meaning:** Copy the contents of Register R1 into Register R2.
*   **Conditional Transfer:** `P: R2 ← R1`
    *   If control signal `P = 1`, then transfer occurs.
    *   Here, `P` acts as the traffic light [web:41][web:50].

### B. Constructing a Common Bus
There are two primary hardware methods to build a shared bus:

#### Method 1: Using Multiplexers (MUX)
*   **Concept:** A "Selector" chooses which register drives the bus.
*   **Hardware:** For `k` registers of `n` bits each, we use `n` Multiplexers of size `k x 1`.
*   **Selection:** $\log_2(k)$ select lines determine the source.
*   **Operation:** If Select lines = `00`, MUX selects Input 0 (Register A); if `01`, Input 1 (Register B), etc [web:42][web:59].

#### Method 2: Using Three-State Buffers (Tri-State)
*   **Concept:** Uses a special gate that has three states: **0, 1, and High-Impedance (Open Circuit)**.
*   **Mechanism:** A decoder ensures only **one** buffer is active (conducting) at a time. All others are in "High-Impedance" (disconnected) state.
*   **Benefit:** Uses less hardware than Multiplexers [web:40][web:49].

## 5. Definitions & Key Terminology
| Term | Definition |
| :--- | :--- |
| **Micro-operation** | An elementary operation performed on data stored in registers (Shift, Load, Add). |
| **High-Impedance (Hi-Z)** | An electrical state where the circuit acts like an open switch (disconnected), preventing short circuits. |
| **Dest ← Src** | The standard RTL format where the arrow points to the destination. |

## 6. Visual Learning

**DIAGRAM DESCRIPTION: Bus System using 4x1 MUX**
*   **Components:** Four 4-bit Registers (A, B, C, D) and four 4x1 Multiplexers.
*   **Connections:**
    *   Bit 0 of all registers connects to MUX-0.
    *   Bit 1 of all registers connects to MUX-1.
    *   ...
*   **Output:** The outputs of the 4 MUXes form the 4-line Data Bus.
*   **Control:** Two Select lines ($S_1, S_0$) feed into all MUXes to pick the source register.

**TABLE: MUX Selection Logic**
| S1 | S0 | Selected Register | Bus Content |
| :--- | :--- | :--- | :--- |
| 0 | 0 | Register A | Bus ← A |
| 0 | 1 | Register B | Bus ← B |
| 1 | 0 | Register C | Bus ← C |
| 1 | 1 | Register D | Bus ← D |

## 7. Working / Operation
**Scenario:** Transfer R1 to R2 (`R2 ← R1`)
1.  **Source Selection:** CPU sets MUX Select lines to the index of R1.
2.  **Bus Active:** R1's data appears on the Common Bus.
3.  **Destination Load:** CPU asserts the `LOAD` signal on R2.
4.  **Transfer:** On the next clock pulse, R2 captures data from the Bus.

## 8. Examples
*   *RTL Statement:* `T: R1 ← R2, R2 ← R1` (Swap operation, requires temporary storage in hardware or simultaneous edge-triggering).

## 9. Lecturer Notes
*   **Visual Aid:** Use colored chalk to trace the path of Bit 0 from "Register A" through "MUX 0" to the "Bus".
*   **Key Distinction:** Explain that Multiplexers are "Digital Logic Switches" while Tri-State Buffers are "Electrical Switches".

## 10. Exam-Oriented Highlights
*   **Q:** How many MUXes are needed for a bus connecting four 8-bit registers? **A:** 8 MUXes (one per bit), each being 4x1 size.
*   **Q:** What is the "High-Impedance" state? **A:** It is the "disconnected" state that allows multiple outputs to share a wire without short-circuiting [web:40].

## 11. Summary
Data moves between registers using a **Common Bus**. The bus source is selected using **Multiplexers** (logical selection) or **Three-State Buffers** (electrical isolation). RTL notation (`Dest ← Src`) precisely describes these movements.
