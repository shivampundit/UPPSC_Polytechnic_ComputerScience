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

## 6. Visual Learning 🎨

### 📊 Diagram 1: Bus System Using 4×1 Multiplexers

> **Common Bus Structure with MUX Selection**
> 
> ```
>   4-bit Registers:  A        B        C        D
>                   ┌────┐   ┌────┐   ┌────┐   ┌────┐
>   Bit 3           │ A₃ │   │ B₃ │   │ C₃ │   │ D₃ │
>                   └─┬──┘   └─┬──┘   └─┬──┘   └─┬──┘
>                     │        │        │        │
>                     └────┬───┴────┬───┴────┬───┘
>                          │        │        │
>                       ┌──▼────────▼────────▼───┐
>                       │      4×1 MUX-3         │
>                       │   (Select: S₁S₀)       │
>                       └────────────┬───────────┘
>                                    ▼
>                              Bus Line 3 ═══════►
> 
>   Bit 2           │ A₂ │   │ B₂ │   │ C₂ │   │ D₂ │
>                   └─┬──┘   └─┬──┘   └─┬──┘   └─┬──┘
>                     └────┬───┴────┬───┴────┬───┘
>                       ┌──▼────────▼────────▼───┐
>                       │      4×1 MUX-2         │
>                       └────────────┬───────────┘
>                                    ▼
>                              Bus Line 2 ═══════►
> 
>   Bit 1           │ A₁ │   │ B₁ │   │ C₁ │   │ D₁ │
>                   └─┬──┘   └─┬──┘   └─┬──┘   └─┬──┘
>                     └────┬───┴────┬───┴────┬───┘
>                       ┌──▼────────▼────────▼───┐
>                       │      4×1 MUX-1         │
>                       └────────────┬───────────┘
>                                    ▼
>                              Bus Line 1 ═══════►
> 
>   Bit 0           │ A₀ │   │ B₀ │   │ C₀ │   │ D₀ │
>   (LSB)           └─┬──┘   └─┬──┘   └─┬──┘   └─┬──┘
>                     └────┬───┴────┬───┴────┬───┘
>                       ┌──▼────────▼────────▼───┐
>                       │      4×1 MUX-0         │
>                       └────────────┬───────────┘
>                                    ▼
>                              Bus Line 0 ═══════►
> 
>                   Select Lines: S₁ S₀
>                                  ║  ║
>                      (Control from CPU)
> ```

**🔑 Key Components:**

| Component | Quantity | Function |
|:---------:|:--------:|:---------|
| **📦 Registers** | 4 (A, B, C, D) | 4-bit data storage units |
| **🔀 Multiplexers** | 4 (one per bit) | Select which register drives each bus line |
| **📏 Data Bus** | 4 lines | Transfer selected register's data |
| **🎛️ Select Lines** | 2 (S₁, S₀) | Control which register is selected |

---

### 🗂️ Table: MUX Selection Logic

| S₁ | S₀ | Binary | Selected Register | Bus Content | Operation |
|:--:|:--:|:------:|:-----------------:|:-----------:|:----------|
| 0 | 0 | `00` | **Register A** | `Bus ← A` | A's 4 bits appear on bus |
| 0 | 1 | `01` | **Register B** | `Bus ← B` | B's 4 bits appear on bus |
| 1 | 0 | `10` | **Register C** | `Bus ← C` | C's 4 bits appear on bus |
| 1 | 1 | `11` | **Register D** | `Bus ← D` | D's 4 bits appear on bus |

**💡 Formula**: For `k` registers, need `log₂(k)` select lines
- 4 registers → log₂(4) = **2 select lines** ✅
- 8 registers → log₂(8) = **3 select lines**
- 16 registers → log₂(16) = **4 select lines**

---

### 🔄 Diagram 2: Three-State Buffer Bus System

> **Tri-State Logic for Bus Control**
> 
> ```
>        Register A          Register B          Register C
>       ┌──────────┐        ┌──────────┐        ┌──────────┐
>       │  1 0 1 1 │        │  0 1 0 0 │        │  1 1 1 0 │
>       └────┬─────┘        └────┬─────┘        └────┬─────┘
>            │                   │                    │
>       ┌────▼─────┐        ┌────▼─────┐        ┌────▼─────┐
>       │ Tri-State│        │ Tri-State│        │ Tri-State│
>       │  Buffer  │        │  Buffer  │        │  Buffer  │
>       │  Enable  │        │  Enable  │        │  Enable  │
>       └────┬─────┘        └────┬─────┘        └────┬─────┘
>            │ E₀                │ E₁                 │ E₂
>            │                   │                    │
>            └───────────┬───────┴────────────────────┘
>                        │
>              ══════════╪══════════  Common Bus
>                        │
>                        ▼
>                  To Destination
> 
>       Decoder: Only ONE Enable (E) can be HIGH at a time
>       ┌─────────────────────────────────────────┐
>       │  If E₀=1: Buffer A conducts  (0, 1)     │
>       │  If E₁=1: Buffer B conducts  (0, 1)     │
>       │  If E₂=1: Buffer C conducts  (0, 1)     │
>       │  Others:  High-Z (disconnected) ⊥       │
>       └─────────────────────────────────────────┘
> ```

**🎯 Three-State Logic Levels:**

| State | Output | Electrical Behavior | Description |
|:-----:|:------:|:-------------------:|:------------|
| **0** | LOW | Connected to Ground | Logic 0 |
| **1** | HIGH | Connected to Vcc | Logic 1 |
| **Z** | High-Z | Open Circuit | Disconnected (floating) |

**✅ Advantages of Tri-State Buffers:**
- 🟢 **Less Hardware**: No multiplexers needed
- 🟢 **Cost Effective**: Simpler circuitry
- 🟢 **No Short Circuits**: High-Z prevents bus conflicts
- 🟢 **Scalable**: Easy to add more registers

**⚠️ Critical Rule**: Only ONE buffer can be enabled at a time!

---

### 📝 Register Transfer Language (RTL) Notation

> **Symbolic Representation of Data Movement**

**Basic Transfer Syntax:**

```
Destination ← Source
```

**Examples with Visualization:**

| RTL Statement | Visual Representation | Meaning |
|:-------------|:---------------------|:--------|
| `R2 ← R1` | `R1 ──────► R2` | Copy contents of R1 to R2 |
| `R3 ← R1 + R2` | `R1 ──┐`<br>`R2 ──┼─[ALU]──► R3`<br>`      └─ +` | Add R1 and R2, store in R3 |
| `P: R2 ← R1` | `R1 ──[P=1?]──► R2` | If P=1, transfer R1 to R2 |
| `R1 ← R1 + 1` | `R1 ──[+1]──► R1` | Increment R1 by 1 |

**🎛️ Conditional Transfer Format:**

```
Control_Signal: Destination ← Source
       ↓              ↓           ↓
   If P=1:         R2    ←      R1

   Translation: "IF P is true (1), THEN copy R1 to R2"
```

---

### 🔄 Flowchart: Bus Transfer Operation (R2 ← R1)

```
┌─────────────────────────────────────┐
│  START: Transfer R1 to R2           │
└──────────────┬──────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│ Step 1: SELECT SOURCE                │
│ CPU sets MUX select lines to R1      │
│ (e.g., S₁S₀ = 00 if R1 is at 00)    │
└──────────────┬───────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│ Step 2: BUS ACTIVE                   │
│ R1's data appears on Common Bus      │
│ (All 4 MUX outputs = R1's bits)      │
└──────────────┬───────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│ Step 3: ENABLE DESTINATION           │
│ CPU asserts LOAD signal on R2        │
│ (R2's input latch is opened)         │
└──────────────┬───────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│ Step 4: CLOCK PULSE                  │
│ On rising/falling edge:              │
│ R2 captures data from bus            │
└──────────────┬───────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│ Step 5: COMPLETE                     │
│ R2 now contains copy of R1           │
│ Original R1 remains unchanged        │
└──────────────────────────────────────┘
```

---

### 💡 Hardware Calculation Example

**Problem**: Design a common bus for 8 registers of 16 bits each using MUX method.

**Solution**:

| Parameter | Calculation | Result |
|:----------|:------------|:-------|
| **Number of Registers (k)** | Given | 8 |
| **Bits per Register (n)** | Given | 16 |
| **Select Lines needed** | log₂(8) | 3 lines (S₂S₁S₀) |
| **MUX size** | k inputs × 1 output | 8×1 MUX |
| **Number of MUXes** | One per bit | 16 MUXes |
| **Total MUX inputs** | 16 × 8 | 128 input lines |
| **Bus width** | n bits | 16 lines |

**📊 Visual Summary:**
```
8 Registers (16-bit) ─────► 16 MUXes (8×1 each) ─────► 16-line Bus
                                   ▲
                                   │
                              3 Select Lines
```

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
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 04: Bus Arbitration](../Module_01_Functional_Units_and_Buses/Chapter_04_Bus_Arbitration.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 06: Memory Transfer ➡️](Chapter_06_Memory_Transfer.md)

</div>
