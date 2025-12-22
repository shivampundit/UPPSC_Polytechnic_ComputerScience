# Quick Revision Notes: Computer Organization & Architecture

## 1. Functional Units & Bus Architecture
*   **Von Neumann Architecture:** Stored program concept. Instructions and data stored in the same memory.
*   **Functional Units:** Input, Output, Memory, Arithmetic Logic Unit (ALU), Control Unit (CU).
    *   *CPU* = ALU + CU + Registers.
*   **Bus:** Shared communication path consisting of lines.
    *   *Address Bus:* Unidirectional (CPU $\to$ Memory/IO). Width determines addressable memory ($2^N$).
    *   *Data Bus:* Bidirectional. Width determines word size.
    *   *Control Bus:* Carries timing/status signals (Read, Write, Ack).
*   **Bus Arbitration:** Deciding which device gets bus control (Bus Master).
    *   *Daisy Chaining:* Serial priority (Hardware cheap, slow, propagation delay).
    *   *Polling:* Controller queries devices (Flexible, software overhead).
    *   *Independent Request:* Separate request lines (Fastest, complex hardware).

## 2. Register Transfer & Micro-operations
*   **RTL (Register Transfer Language):** Symbolic notation (e.g., $P: R2 \leftarrow R1$).
*   **Three-State Buffer:** Gates with High-Impedance (Hi-Z) state. Used to connect multiple registers to a common bus without short circuits.
*   **Micro-operations:**
    *   *Register Transfer:* Move data.
    *   *Arithmetic:* Add, Sub, Inc, Dec.
    *   *Logic:* AND, OR, XOR, NOT (Bit manipulation).
    *   *Shift:* Logical, Arithmetic (preserves sign), Circular.

## 3. Processor Organization
*   **General Register Org:** CPU has bank of registers (R0-R7). Uses MUXes for operand selection. Fast, versatile.
*   **Stack Org:** LIFO principle. Zero-address instructions (`ADD`).
    *   *PUSH:* $SP \leftarrow SP - 1; M[SP] \leftarrow DR$ (assuming stack grows down).
    *   *POP:* $DR \leftarrow M[SP]; SP \leftarrow SP + 1$.
*   **Addressing Modes (V. IMP):**
    *   *Immediate:* Operand in instruction (Fast, limited range).
    *   *Direct/Absolute:* Address in instruction.
    *   *Indirect:* Pointer to operand (Slower, flexible).
    *   *Register:* Operand in register.
    *   *Register Indirect:* Register holds address (Arrays/Pointers).
    *   *PC Relative:* $EA = PC + Offset$ (Relocatable code, branching).
    *   *Indexed:* $EA = Base + Index$ (Arrays).

## 4. ALU & Control Unit
*   **ALU:** Combinational circuit. Performs calc. Flags: Z (Zero), S (Sign), C (Carry), V (Overflow).
*   **Control Unit Types:**
    *   *Hardwired:* Logic gates/Flip-flops. Fast, inflexible (RISC).
    *   *Microprogrammed:* Control memory (ROM) stores micro-instructions. Flexible, slower (CISC).
        *   *Control Memory:* Stores micro-program.
        *   *Control Address Register (CAR):* Pointer to next micro-instruction.

## 5. Memory & I/O Organization
*   **Memory Hierarchy:** Registers (Fastest) > Cache > Main Memory > Aux Memory (Slowest).
*   **Locality of Reference:** Basis for Cache. Spatial (nearby addresses), Temporal (same address recently).
*   **I/O Interface:** Bridges speed mismatch between CPU and Peripherals. Decodes addresses, buffers data.
*   **I/O Mapping:**
    *   *Memory Mapped I/O:* IO treated as memory (Same bus/instructions).
    *   *Isolated I/O:* Separate address space (Special `IN`/`OUT` instructions).

## 6. Interrupts & Data Transfer
*   **Interrupts:** Hardware signal stopping current exec to run ISR.
    *   *Vectored:* Device gives address. *Non-Vectored:* CPU polls.
    *   *Maskable:* Can be ignored. *NMI:* Cannot be ignored.
    *   *Priority:* Daisy chain (Hardware), Polling (Software).
*   **Data Transfer Modes:**
    *   *Programmed I/O:* CPU waits (Busy-wait/Polling). Wastes cycles.
    *   *Interrupt Driven:* CPU does other work, interrupted by device.
    *   *DMA (Direct Memory Access):* Hardware controller transfers block Memory $\leftrightarrow$ IO. CPU idle or cycle stealing.
        *   *Burst Mode:* Lock bus for full block.
        *   *Cycle Stealing:* Transfer 1 word, release bus.

## 7. Communication Standards
*   **Transmission:**
    *   *Synchronous:* Common clock, blocks of data, high efficiency.
    *   *Asynchronous:* Start/Stop bits, byte-by-byte, lower efficiency.
*   **Interfaces:**
    *   *RS-232:* Serial, voltage levels (Logic 0 = +V, Logic 1 = -V). Point-to-point.
    *   *USB:* Serial, Tiered Star, Polled by Host, Differential signaling.
    *   *IEEE 1394 (FireWire):* Isochronous (Real-time video), Peer-to-peer.
---

## 📚 Navigation

<div align="center">

⬅️ Previous: *None* | [🏠 Table of Contents](../README.md) | [Next: Tables Summary ➡️](Tables_Summary.md)

</div>
