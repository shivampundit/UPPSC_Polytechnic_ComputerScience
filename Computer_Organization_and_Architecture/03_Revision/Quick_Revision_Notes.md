# Quick Revision Notes: Computer Organization & Architecture
## 📚 Navigation

<div align="center">

⬅️ Previous: *None* | [🏠 Table of Contents](../README.md) | [Next: Tables Summary ➡️](Tables_Summary.md)

</div>
## 1. Functional Units & Bus Architecture
*   **Von Neumann Architecture:** Stored program concept. Instructions and data stored in the same memory.
    *   Single memory space for both instructions and data
    *   Sequential execution (Fetch-Decode-Execute cycle)
    *   **Contrast with Harvard:** Separate instruction and data memories (faster, more expensive)
*   **Functional Units:** Input, Output, Memory, Arithmetic Logic Unit (ALU), Control Unit (CU).
    *   *CPU* = ALU + CU + Registers
    *   *Input Unit:* Keyboard, mouse, scanner (converts external data to binary)
    *   *Output Unit:* Monitor, printer (converts binary to human-readable form)
    *   *Memory:* Primary (RAM, Cache) and Secondary (HDD, SSD)
*   **Bus:** Shared communication path consisting of lines.
    *   *Address Bus:* Unidirectional (CPU $\to$ Memory/IO). Width determines addressable memory ($2^N$).
        *   Example: 32-bit address bus can address $2^{32}$ = 4 GB memory
    *   *Data Bus:* Bidirectional. Width determines word size.
        *   Example: 64-bit data bus transfers 8 bytes per cycle
    *   *Control Bus:* Carries timing/status signals (Read, Write, Ack, Clock, Reset, IRQ).
*   **Bus Arbitration:** Deciding which device gets bus control (Bus Master).
    *   *Daisy Chaining:* Serial priority (Hardware cheap, slow, propagation delay).
        *   Devices connected in series; priority decreases down the chain
    *   *Polling:* Controller queries devices (Flexible, software overhead).
        *   Controller asks each device "Do you need the bus?"
    *   *Independent Request:* Separate request lines (Fastest, complex hardware).
        *   Each device has dedicated request/grant lines to arbiter

## 2. Register Transfer & Micro-operations
*   **RTL (Register Transfer Language):** Symbolic notation (e.g., $P: R2 \leftarrow R1$).
    *   Condition $P$ must be true for transfer to occur
    *   Example: $T_0: MAR \leftarrow PC$ (During fetch cycle, load PC into MAR)
    *   Multiple transfers: $R1 \leftarrow R2, R2 \leftarrow R1$ (simultaneous/parallel)
*   **Three-State Buffer:** Gates with High-Impedance (Hi-Z) state. Used to connect multiple registers to a common bus without short circuits.
    *   States: Logic 0, Logic 1, High-Z (disconnected)
    *   Enables multiple outputs on same bus without conflict
*   **Micro-operations:**
    *   *Register Transfer:* Move data ($R1 \leftarrow R2$).
    *   *Arithmetic:* Add, Sub, Inc, Dec, Complement.
        *   Example: $R1 \leftarrow R1 + R2$ (Add contents)
        *   With carry: $R1 \leftarrow R1 + R2 + C$
    *   *Logic:* AND, OR, XOR, NOT (Bit manipulation).
        *   Example: $R1 \leftarrow R1 \land R2$ (Bitwise AND for masking)
        *   Clear bits: $R1 \leftarrow R1 \land \overline{Mask}$
    *   *Shift:* Logical, Arithmetic (preserves sign), Circular.
        *   Logical Shift Right (LSR): Fill with 0, used for unsigned division by 2
        *   Arithmetic Shift Right (ASR): Preserve sign bit, signed division
        *   Circular/Rotate: Bits wrap around, no data loss

## 3. Processor Organization
*   **General Register Org:** CPU has bank of registers (R0-R7). Uses MUXes for operand selection. Fast, versatile.
    *   Operands can be any register combination
    *   Example: `ADD R1, R2, R3` means $R1 \leftarrow R2 + R3$
    *   Advantages: Reduced memory access, flexible addressing
*   **Stack Org:** LIFO principle. Zero-address instructions (`ADD`).
    *   *PUSH:* $SP \leftarrow SP - 1; M[SP] \leftarrow DR$ (assuming stack grows down).
    *   *POP:* $DR \leftarrow M[SP]; SP \leftarrow SP + 1$.
    *   Example: `ADD` pops two values, adds them, pushes result
    *   Compact code but slower due to memory access
*   **Accumulator Org:** Single register (AC) for operations. One-address instructions.
    *   Example: `ADD X` means $AC \leftarrow AC + M[X]$
    *   Simple hardware, limited flexibility
*   **Addressing Modes (V. IMP):**
    *   *Immediate:* Operand in instruction (Fast, limited range).
        *   Example: `MOV R1, #5` (Load constant 5)
        *   Fastest (no memory access), limited to small constants
    *   *Direct/Absolute:* Address in instruction.
        *   Example: `LOAD 2000` (Load from memory location 2000)
        *   Simple, limited address range (depends on instruction bits)
    *   *Indirect:* Pointer to operand (Slower, flexible).
        *   Example: `LOAD (2000)` (Load from address stored at 2000)
        *   Useful for pointers, requires two memory accesses
    *   *Register:* Operand in register.
        *   Example: `ADD R1, R2` (Add register R2 to R1)
        *   Fastest mode (no memory access)
    *   *Register Indirect:* Register holds address (Arrays/Pointers).
        *   Example: `LOAD (R1)` (Load from address in R1)
        *   One memory access, flexible for arrays
    *   *PC Relative:* $EA = PC + Offset$ (Relocatable code, branching).
        *   Example: `JMP +10` (Jump 10 locations forward)
        *   Used in branches, position-independent code
    *   *Indexed:* $EA = Base + Index$ (Arrays).
        *   Example: `LOAD 100(R1)` means address = 100 + [R1]
        *   Perfect for array access: Base = array start, Index = element number
    *   *Auto-increment/decrement:* Modify register after/before use
        *   Example: `LOAD (R1)+` (Load from [R1], then increment R1)

## 4. ALU & Control Unit
*   **ALU:** Combinational circuit. Performs arithmetic and logical operations.
    *   *Flags:* Z (Zero), S (Sign), C (Carry), V (Overflow), P (Parity)
    *   Zero flag: Set when result is 0
    *   Sign flag: MSB of result (negative in 2's complement)
    *   Carry flag: Unsigned overflow (carry out of MSB)
    *   Overflow flag: Signed overflow (incorrect sign in result)
    *   Example: Adding two large positive numbers giving negative result
*   **Control Unit Types:**
    *   *Hardwired:* Logic gates/Flip-flops. Fast, inflexible (RISC).
        *   Uses combinational logic for instruction decoding
        *   Fixed instruction set, difficult to modify
        *   Examples: MIPS, ARM processors
        *   Advantages: High speed, simple design for RISC
        *   Disadvantages: Complex wiring for CISC, hard to debug/modify
    *   *Microprogrammed:* Control memory (ROM) stores micro-instructions. Flexible, slower (CISC).
        *   *Control Memory:* Stores micro-programs (sequences of micro-instructions).
        *   *Control Address Register (CAR):* Pointer to next micro-instruction.
        *   *Control Data Register (CDR):* Holds current micro-instruction.
        *   Each instruction = sequence of micro-instructions
        *   Advantages: Easy to modify, add instructions (change ROM)
        *   Disadvantages: Slower (memory access), more complex
        *   Used in: Intel x86, Motorola 68000

## 5. Memory & I/O Organization
*   **Memory Hierarchy:** Registers (Fastest) > Cache > Main Memory > Aux Memory (Slowest).
    *   Tradeoff: Speed vs. Capacity vs. Cost
    *   Registers: ~1 ns, ~1 KB, $$$$
    *   Cache: ~5-10 ns, ~256 KB - 32 MB, $$$
    *   Main Memory (RAM): ~50-100 ns, ~4-64 GB, $$
    *   Hard Disk: ~5-10 ms, ~500 GB - 4 TB, $
*   **Cache Memory:**
    *   *Mapping Techniques:*
        *   Direct Mapped: Each block has fixed cache line. Simple, high conflict misses.
        *   Fully Associative: Block can go anywhere. Expensive, no conflict misses.
        *   Set Associative (N-way): Compromise between above two. Most common.
    *   *Replacement Policies:* FIFO, LRU (Least Recently Used), Random
    *   *Write Policies:*
        *   Write-Through: Update cache and memory simultaneously (Simple, slow)
        *   Write-Back: Update only cache, write to memory on eviction (Fast, complex)
*   **Locality of Reference:** Basis for Cache. Spatial (nearby addresses), Temporal (same address recently).
    *   Temporal: Recently accessed data likely accessed again (loops, variables)
    *   Spatial: Adjacent memory locations likely accessed together (arrays, sequential code)
*   **Virtual Memory:**
    *   Technique to use disk as extension of RAM
    *   *Paging:* Fixed-size blocks (pages), simple hardware
    *   *Segmentation:* Variable-size logical units, easier programming
    *   *Page Table:* Maps virtual to physical addresses
    *   *TLB (Translation Lookaside Buffer):* Cache for page table entries
*   **I/O Interface:** Bridges speed mismatch between CPU and Peripherals. Decodes addresses, buffers data.
    *   Functions: Address decoding, data buffering, status reporting, control signals
    *   Contains: Data Register, Status Register, Control Register
*   **I/O Mapping:**
    *   *Memory Mapped I/O:* IO treated as memory (Same bus/instructions).
        *   Advantages: No special instructions, full instruction set for I/O
        *   Disadvantages: Reduces memory address space, slower (cache issues)
    *   *Isolated I/O:* Separate address space (Special `IN`/`OUT` instructions).
        *   Advantages: Full memory space, clear separation
        *   Disadvantages: Needs special instructions, additional control lines

## 6. Interrupts & Data Transfer
*   **Interrupts:** Hardware signal stopping current execution to run ISR (Interrupt Service Routine).
    *   *Vectored:* Device gives ISR address directly. Fast, dedicated vectors.
        *   Example: Device provides vector number, CPU uses interrupt vector table
    *   *Non-Vectored:* CPU polls devices to find source. Slower, software overhead.
        *   Example: Single interrupt line, CPU checks each device status
    *   *Maskable:* Can be disabled/ignored by CPU (CLI instruction). Normal peripherals.
    *   *NMI (Non-Maskable Interrupt):* Cannot be ignored. Critical events (power failure, hardware errors).
    *   *Priority:* Daisy chain (Hardware), Polling (Software), Dedicated logic.
    *   *Interrupt Cycle:* Save PC/flags → Disable interrupts → Jump to ISR → Execute ISR → Restore state → Resume
*   **Data Transfer Modes:**
    *   *Programmed I/O (PIO):* CPU waits (Busy-wait/Polling). Wastes cycles.
        *   CPU continuously checks device status
        *   Simple hardware, inefficient CPU usage
        *   Example: `while(!DeviceReady); ReadData();`
        *   Used for: Simple, slow devices
    *   *Interrupt Driven I/O:* CPU does other work, interrupted when device ready.
        *   Device sends interrupt when ready
        *   CPU not blocked, better utilization
        *   Overhead: Context switching for each byte/word
        *   Used for: Keyboards, mice, moderate-speed devices
    *   *DMA (Direct Memory Access):* Hardware controller transfers block Memory $\leftrightarrow$ IO directly.
        *   CPU initializes DMA (source, destination, count)
        *   DMA controller takes over bus, transfers data
        *   CPU idle or continues execution (cycle stealing)
        *   Interrupt when complete
        *   *Burst Mode:* Lock bus for full block transfer. Fast, CPU completely blocked.
        *   *Cycle Stealing:* Transfer 1 word, release bus. CPU can use bus between transfers.
        *   *Transparent Mode:* Transfer when bus idle. No CPU slowdown.
        *   Used for: High-speed devices (disk, network, video)

## 7. Communication Standards
*   **Transmission:**
    *   *Synchronous:* Common clock signal, blocks of data, high efficiency, no start/stop bits.
        *   Used in: High-speed networks, computer buses
        *   Requires: Clock synchronization between sender and receiver
        *   Protocols: SDLC, HDLC, USB (isochronous mode)
    *   *Asynchronous:* Start/Stop bits, byte-by-byte, lower efficiency, simple.
        *   Each byte has: 1 start bit + 7-8 data bits + optional parity + 1-2 stop bits
        *   No clock needed, self-synchronizing per byte
        *   Used in: UART, RS-232, serial communication
        *   Efficiency = Data bits / Total frame bits
*   **Serial vs Parallel:**
    *   *Serial:* One bit at a time, one wire. Long distances, slower per wire, but faster overall at high speeds.
    *   *Parallel:* Multiple bits simultaneously, multiple wires. Short distances, skew issues.
*   **Interfaces:**
    *   *RS-232:* Serial, voltage levels (Logic 0 = +3 to +15V, Logic 1 = -3 to -15V). Point-to-point.
        *   Asynchronous, slow (up to 115.2 Kbps typically)
        *   Max distance: ~15 meters
        *   Used in: Modems, old mice, terminals
        *   Signals: TxD (Transmit), RxD (Receive), RTS, CTS, DTR, DSR
    *   *USB (Universal Serial Bus):* Serial, Tiered Star topology, Polled by Host, Differential signaling.
        *   Versions: USB 1.1 (12 Mbps), 2.0 (480 Mbps), 3.0 (5 Gbps), 3.1 (10 Gbps), 4.0 (40 Gbps)
        *   Host-controlled (polling), plug-and-play, hot-swappable
        *   Max devices: 127 per controller
        *   Power delivery: Up to 100W (USB PD)
    *   *IEEE 1394 (FireWire):* Isochronous (guaranteed bandwidth for real-time), Peer-to-peer.
        *   Speeds: 400, 800, 1600, 3200 Mbps
        *   No host needed, any device can initiate transfer
        *   Used in: Video cameras, professional audio, external hard drives
    *   *PCI Express (PCIe):* Serial, point-to-point, lanes (x1, x4, x8, x16).
        *   Each lane: Full-duplex, dedicated connection
        *   PCIe 3.0: ~1 GB/s per lane, PCIe 4.0: ~2 GB/s per lane
        *   Used in: GPUs, SSDs, network cards
    *   *Ethernet:* CSMA/CD (wired), CSMA/CA (wireless).
        *   Speeds: 10 Mbps (10BASE-T), 100 Mbps (Fast), 1 Gbps (Gigabit), 10 Gbps, 100 Gbps
        *   Packet-based, collision detection/avoidance

## 8. Important Formulas (Quick Reference)
*   **Memory Addressing:** Max Memory = $2^{Address\_Bus\_Width}$ bytes
*   **Cache AMAT:** $AMAT = T_c + (1-H) \times T_m$
*   **Cache Bits:**
    *   Block Offset = $\log_2(Block\_Size)$
    *   Direct Map: Line = $\log_2(Num\_Lines)$, Tag = Address - Line - Offset
    *   Set Associative: Set = $\log_2(Num\_Sets)$, Tag = Address - Set - Offset
*   **DMA:** CPU Block % = $(DMA\_Rate / Bus\_Rate) \times 100$
*   **Serial Efficiency:** $\eta = Data\_Bits / Total\_Frame\_Bits \times 100$
*   **Bus Bandwidth:** $BW = Bus\_Width \times Frequency$

## 9. Key Differences (Exam Important)

| **Aspect** | **Option A** | **Option B** |
|:-----------|:-------------|:-------------|
| **Architecture** | Von Neumann (Single memory) | Harvard (Separate I/D memory) |
| **Control Unit** | Hardwired (Fast, RISC) | Microprogrammed (Flexible, CISC) |
| **I/O Mapping** | Memory-mapped (Same address space) | Isolated (Separate I/O space) |
| **Cache Write** | Write-Through (Simple, slow) | Write-Back (Fast, complex) |
| **Cache Mapping** | Direct (Simple, conflicts) | Set-Associative (Balanced) | Fully Associative (Expensive, no conflicts) |
| **Interrupts** | Vectored (Fast, direct address) | Non-Vectored (Slow, polling) |
| **Data Transfer** | Programmed I/O (CPU waits) | Interrupt (CPU free) | DMA (Block transfer) |
| **Transmission** | Synchronous (Clock, efficient) | Asynchronous (Start/Stop, simple) |
---

 
