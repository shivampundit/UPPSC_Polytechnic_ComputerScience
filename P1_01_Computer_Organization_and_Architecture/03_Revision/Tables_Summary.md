# Tables Summary - Computer Organization & Architecture

### Contents
- Bus Types Comparison
- Bus Arbitration Methods
- Addressing Modes Summary
- Cache Mapping Techniques
- Cache Write Policies
- Pipelining Hazards
- Virtual Memory Page Tables
- Interrupt Types & Priority
- DMA Transfer Modes
## 📚 Navigation

<div align="center">

[⬅️ Previous: Quick Revision Notes](Quick_Revision_Notes.md) | [🏠 Table of Contents](../README.md) | [Next: Flowcharts Summary ➡️](Flowcharts_Summary.md)

</div>
## 1. Bus Types Comparison

| **Bus Type** | **Direction** | **Purpose** | **Width** | **Example** |
|:-------------|:--------------|:------------|:----------|:------------|
| **Address Bus** | Unidirectional (CPU → Memory/IO) | Carries memory/IO addresses | 16-64 bits | 32-bit = 4GB addressable |
| **Data Bus** | Bidirectional | Transfers data between components | 8-64 bits | 64-bit = 8 bytes/transfer |
| **Control Bus** | Mixed (uni/bidirectional) | Carries control signals | Varies | Read, Write, IRQ, Clock |

---

## 2. Bus Arbitration Methods

| **Method** | **Priority** | **Hardware** | **Speed** | **Flexibility** | **Use Case** |
|:-----------|:-------------|:-------------|:----------|:----------------|:-------------|
| **Daisy Chaining** | Serial (fixed) | Simple (cheap) | Slow | Low | Simple systems, few devices |
| **Polling** | Software-defined | Moderate | Moderate | High | Dynamic priority needs |
| **Independent Request** | Parallel (fixed) | Complex (expensive) | Fast | Low | High-performance systems |

---

## 3. Addressing Modes Summary

| **Mode** | **Effective Address** | **Example** | **Speed** | **Use** |
|:---------|:---------------------|:------------|:----------|:--------|
| **Immediate** | Operand IS value | `MOV R1, #5` | Fastest | Constants |
| **Direct** | EA = Address in instruction | `LOAD 200` | Fast | Global variables |
| **Indirect** | EA = M[Address] | `LOAD (200)` | Slow | Pointers |
| **Register** | EA = Register | `ADD R1, R2` | Fastest | Frequently used data |
| **Register Indirect** | EA = [Register] | `LOAD (R1)` | Fast | Arrays, dynamic data |
| **PC Relative** | EA = PC + Offset | `JMP +10` | Fast | Branches, position-independent code |
| **Indexed** | EA = Base + Index | `LOAD 100(R1)` | Fast | Array access |
| **Auto-increment** | EA = [R], R++ | `LOAD (R1)+` | Fast | Sequential access |
| **Auto-decrement** | R--, EA = [R] | `LOAD -(R1)` | Fast | Stack operations |

---

## 4. Cache Mapping Techniques

| **Technique** | **Mapping** | **Hardware** | **Hit Rate** | **Conflict** | **Search** |
|:--------------|:------------|:-------------|:-------------|:-------------|:-----------|
| **Direct Mapped** | Block → Fixed line | Simple | Lower | High (conflicts) | O(1) fast |
| **Fully Associative** | Block → Any line | Complex | Highest | None | O(n) slow |
| **Set Associative (k-way)** | Block → Set of k lines | Moderate | High | Low | O(k) moderate |

**Address Format:**
- Direct: `[Tag | Line | Offset]`
- Fully: `[Tag | Offset]`
- Set: `[Tag | Set | Offset]`

---

## 5. Cache Write Policies

| **Policy** | **Update** | **Speed** | **Consistency** | **Complexity** | **Use** |
|:-----------|:-----------|:----------|:----------------|:---------------|:--------|
| **Write-Through** | Cache + Memory simultaneously | Slower writes | Always consistent | Simple | High reliability needed |
| **Write-Back** | Cache only (memory on evict) | Faster writes | Temporarily inconsistent | Complex (dirty bit) | High performance |
| **Write-Around** | Memory only (bypass cache) | Slow | Consistent | Simple | Write-once data |

---

## 6. Memory Hierarchy Characteristics

| **Level** | **Access Time** | **Capacity** | **Cost/Byte** | **Technology** |
|:----------|:----------------|:-------------|:--------------|:---------------|
| **Registers** | 0.5 - 1 ns | ~1 KB | $$$$$ | SRAM |
| **L1 Cache** | 1 - 2 ns | 32 - 128 KB | $$$$ | SRAM |
| **L2 Cache** | 5 - 10 ns | 256 KB - 2 MB | $$$ | SRAM |
| **L3 Cache** | 10 - 20 ns | 4 - 32 MB | $$ | SRAM |
| **Main Memory (RAM)** | 50 - 100 ns | 4 - 64 GB | $ | DRAM |
| **SSD** | 0.1 - 1 ms | 128 GB - 4 TB | $ | Flash |
| **Hard Disk** | 5 - 10 ms | 500 GB - 16 TB | ¢ | Magnetic |

---

## 7. Interrupt Types

| **Type** | **Can be Masked?** | **Source** | **Priority** | **Example** |
|:---------|:-------------------|:-----------|:-------------|:------------|
| **Maskable** | Yes (CLI/STI) | Peripherals | Lower | Keyboard, Mouse, Timer |
| **Non-Maskable (NMI)** | No | Critical events | Highest | Power failure, Parity error |
| **Software** | N/A | Software instruction | Varies | System calls (INT 21h) |
| **Hardware** | Yes/No | External device | Varies | Disk, Network card |

---

## 8. I/O Data Transfer Modes

| **Mode** | **CPU Involvement** | **Speed** | **Efficiency** | **Overhead** | **Use Case** |
|:---------|:--------------------|:----------|:---------------|:-------------|:-------------|
| **Programmed I/O** | Continuous (polling) | Slow | Low (CPU waits) | High | Simple, slow devices |
| **Interrupt-Driven** | Only when ready | Moderate | Moderate | Moderate | Keyboard, mouse |
| **DMA** | Minimal (setup only) | Fast | High | Low | Disk, video, network |

**DMA Sub-modes:**
- **Burst Mode:** CPU blocked entirely during transfer
- **Cycle Stealing:** CPU and DMA alternate bus access
- **Transparent:** DMA uses idle bus cycles only

---

## 9. I/O Mapping Methods

| **Aspect** | **Memory-Mapped I/O** | **Isolated I/O** |
|:-----------|:---------------------|:-----------------|
| **Address Space** | Shared with memory | Separate I/O space |
| **Instructions** | Standard memory instructions (LOAD/STORE) | Special I/O instructions (IN/OUT) |
| **Address Lines** | Same as memory | Additional I/O control line |
| **Advantages** | No special instructions, full instruction set | Full memory space, clear separation |
| **Disadvantages** | Reduces memory space | Need special instructions |
| **Examples** | Most RISC processors | Intel x86 (supports both) |

---

## 10. Control Unit Types

| **Aspect** | **Hardwired Control** | **Microprogrammed Control** |
|:-----------|:---------------------|:---------------------------|
| **Implementation** | Logic gates, flip-flops | Control memory (ROM) |
| **Speed** | Fast | Slower (memory access) |
| **Flexibility** | Inflexible (fixed) | Flexible (change microcode) |
| **Complexity** | Complex for CISC | Simpler design |
| **Modification** | Difficult (redesign hardware) | Easy (update ROM) |
| **Cost** | Higher for CISC | Lower for complex instructions |
| **Used In** | RISC processors | CISC processors (x86, 68000) |

---

## 11. RISC vs CISC Comparison

| **Characteristic** | **RISC** | **CISC** |
|:------------------|:---------|:---------|
| **Instruction Set** | Small, simple | Large, complex |
| **Instruction Size** | Fixed (32-bit typically) | Variable (1-15 bytes) |
| **Addressing Modes** | Few (2-5) | Many (12-20+) |
| **Execution** | Single cycle (mostly) | Multiple cycles |
| **Pipeline** | Easy to implement | Difficult (variable timing) |
| **Registers** | Many (32+) | Few (8-16) |
| **Memory Access** | Load/Store only | Any instruction |
| **Control Unit** | Hardwired | Microprogrammed |
| **Code Size** | Larger | Smaller |
| **Compiler** | Complex | Simple |
| **Examples** | ARM, MIPS, SPARC, PowerPC | Intel x86, Motorola 68k, VAX |

---

## 12. Serial Communication Standards

| **Standard** | **Type** | **Speed** | **Distance** | **Use** |
|:------------|:---------|:----------|:-------------|:--------|
| **RS-232** | Asynchronous | Up to 115 Kbps | ~15 m | Modems, terminals |
| **USB 2.0** | Synchronous | 480 Mbps | 5 m | Peripherals |
| **USB 3.0** | Synchronous | 5 Gbps | 3 m | External drives |
| **USB 3.1** | Synchronous | 10 Gbps | 3 m | High-speed devices |
| **USB 4.0** | Synchronous | 40 Gbps | 2 m | Displays, storage |
| **FireWire (IEEE 1394)** | Isochronous | 400-3200 Mbps | 4.5 m | Video cameras |
| **Ethernet (1000BASE-T)** | Packet-based | 1 Gbps | 100 m | Networking |
| **PCIe 3.0 (x16)** | Serial | ~16 GB/s | <0.5 m | GPUs, SSDs |

---

## 13. Number System Ranges (8-bit)

| **Representation** | **Range** | **Zero** | **Negation** | **Overflow Detection** |
|:-------------------|:----------|:---------|:-------------|:----------------------|
| **Unsigned** | 0 to 255 | 00000000 | N/A | Carry out ≠ 0 |
| **Sign-Magnitude** | -127 to +127 | +0, -0 (two zeros) | Toggle sign bit | MSB changes incorrectly |
| **1's Complement** | -127 to +127 | +0, -0 (two zeros) | Invert all bits | Carry-in ≠ Carry-out of MSB |
| **2's Complement** | -128 to +127 | 00000000 (one zero) | Invert + 1 | Carry-in ≠ Carry-out of MSB |

---

## 14. Pipelining Hazards

| **Hazard Type** | **Cause** | **Solution** | **Performance Impact** |
|:---------------|:----------|:-------------|:----------------------|
| **Structural** | Resource conflict (same hardware) | Duplicate hardware, stall | Moderate |
| **Data (RAW)** | Read After Write dependency | Forwarding, stall | Low (with forwarding) |
| **Data (WAR)** | Write After Read (out-of-order) | Register renaming | Rare in simple pipelines |
| **Data (WAW)** | Write After Write (out-of-order) | Register renaming | Rare in simple pipelines |
| **Control** | Branch instruction | Branch prediction, delay slot | High if mispredicted |

---

## 15. Virtual Memory Page Table

| **Aspect** | **Single-Level** | **Two-Level** | **Multi-Level** |
|:-----------|:----------------|:--------------|:----------------|
| **Page Table Size** | Large (contiguous) | Moderate (split) | Small (hierarchical) |
| **Memory Waste** | High (sparse addressing) | Low | Very low |
| **Access Time** | 1 memory access | 2 memory accesses | n memory accesses |
| **TLB Importance** | High | Very high | Critical |
| **Used For** | Small address spaces | Medium (32-bit) | Large (64-bit) |

---

## 16. Interrupt Types & Priority

| Type | Trigger | Maskable | Typical Priority |
|:-----|:--------|:---------|:-----------------|
| Hardware (IRQ) | External device | Often maskable | Medium |
| Non-maskable (NMI) | Critical fault | No | Highest |
| Software | Instruction/Trap | Yes | Low/Medium |
| Exceptions | Faults (e.g., divide-by-zero) | Kernel-defined | High |

Priority handling: Vector table lookup → save context → service ISR → restore → return.

---

## 17. DMA Transfer Modes

| Mode | Behavior | Pros | Cons | Use Case |
|:-----|:---------|:-----|:-----|:--------|
| Burst | DMA seizes bus until block done | Fast throughput | CPU starved | Large sequential transfers |
| Cycle Stealing | DMA takes cycles intermittently | CPU proceeds slowly | Slight performance hit | Mixed workloads |
| Transparent | DMA uses bus only when CPU idle | No CPU impact | Lower throughput | Low-priority background copies |

Coordination signals: `HOLD/HLDA` (classic), bus mastering in modern systems.

### Exam Traps
- Addressing mode EA mistakes (direct vs indirect vs indexed); double-check formulas.
- Cache coherence assumptions: mapping ≠ coherence; replacement impacts hit rate.
- Pipeline hazards: distinguish carry/overflow; use forwarding to avoid RAW stalls.
- Virtual memory and TLB: multi-level page walk costs; TLB misses dominate.
- DMA bus control: CPU stalls under burst; expect performance impact in cycle stealing.

 
