# Solved Numerical Problems
## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter-Wise Numericals](Chapter_Wise_Numericals.md) | [🏠 Table of Contents](../README.md) | [Next: Tricks, Tips and Common Mistakes ➡️](Tricks_Tips_and_Common_Mistakes.md)
</div>

## Topic 1: Memory & Cache Organization

### Problem 1: Cache Mapping (Direct Mapped)
**Statement:**  
A computer has a main memory of 64 KB and a cache memory of 4 KB. The block size is 128 Bytes. If Direct Mapping is used, calculate the number of bits required for the Tag, Line (Index), and Block (Byte) Offset fields in the physical address.

**Given Data:**
*   Main Memory (MM) Size = 64 KB = $2^{16}$ Bytes
*   Cache Size = 4 KB = $2^{12}$ Bytes
*   Block Size = 128 Bytes = $2^7$ Bytes
*   Addressing Unit = Byte

**Step-by-Step Solution:**

**Step 1: Calculate Address Width**
*   Address Bits = $\log_2(\text{MM Size}) = \log_2(2^{16}) = 16 \text{ bits}$.

**Step 2: Calculate Offset Bits**
*   Block Offset = $\log_2(\text{Block Size}) = \log_2(128) = 7 \text{ bits}$.

**Step 3: Calculate Number of Cache Lines**
*   No. of Lines = $\frac{\text{Cache Size}}{\text{Block Size}} = \frac{4096}{128} = 32 \text{ lines} = 2^5$.
*   Line (Index) Bits = $\log_2(32) = 5 \text{ bits}$.

**Step 4: Calculate Tag Bits**
*   Tag Bits = Address Width - (Line Bits + Offset Bits)
*   Tag Bits = $16 - (5 + 7) = 16 - 12 = 4 \text{ bits}$.

**Final Answer:**
*   **Tag:** 4 bits
*   **Line:** 5 bits
*   **Offset:** 7 bits

---

### Problem 2: Average Memory Access Time (AMAT)
**Statement:**  
A system uses a cache with an access time of 10 ns and a hit ratio of 90%. The main memory access time is 150 ns. Calculate the Average Memory Access Time.

**Given Data:**
*   Hit Ratio ($H$) = 0.90
*   Miss Ratio ($1-H$) = 0.10
*   Cache Time ($T_c$) = 10 ns
*   Main Memory Time ($T_m$) = 150 ns

**Formula:**
$AMAT = H \times T_c + (1 - H) \times (T_c + T_m)$

**Step-by-Step Solution:**
1.  **Hit Case:** When data is found in cache (90% of time), cost is 10 ns.
2.  **Miss Case:** When data is missing (10% of time), CPU accesses cache (10ns) then memory (150ns) = 160 ns.
    *(Note: Sometimes simplified as just $T_m$ in rough estimates, but strictly it is $T_c + T_m$ or Miss Penalty)*.

3.  **Calculation:**
    $AMAT = 0.90 \times 10 + 0.10 \times (10 + 150)$
    $AMAT = 9 + 0.10 \times 160$
    $AMAT = 9 + 16$
    $AMAT = 25 \text{ ns}$

**Final Answer:**
Average Memory Access Time is **25 ns**.

---

## Topic 2: Addressing Modes

### Problem 3: PC Relative Addressing
**Statement:**  
A program is executing an instruction at address 2000. The instruction is `JMP 20`. The instruction length is 2 words (addresses). If PC-Relative addressing is used, what is the effective target address?

**Given Data:**
*   Current PC (Instruction Address) = 2000
*   Instruction Length = 2
*   Offset (Displacement) = 20 (Decimal)

**Formula:**
$EA = PC_{next} + \text{Offset}$

**Step-by-Step Solution:**
1.  **Update PC:** The PC always points to the *next* instruction during execution.
    $PC_{next} = \text{Current Address} + \text{Instruction Length}$
    $PC_{next} = 2000 + 2 = 2002$.

2.  **Calculate Effective Address:**
    $EA = 2002 + 20 = 2022$.

**Final Answer:**
The effective target address is **2022**.

---

## Topic 3: Data Transfer & DMA

### Problem 4: DMA Cycle Stealing Percentage
**Statement:**  
A hard disk transfers data at a rate of 2 MBps (Megabytes per second). The system bus operates at a clock frequency of 5 MHz and handles 1 Byte per cycle. If DMA uses Cycle Stealing mode, what percentage of bus cycles does the CPU lose?

**Given Data:**
*   I/O Data Rate = 2 MBps = $2 \times 10^6$ Bytes/sec.
*   Bus Frequency = 5 MHz = $5 \times 10^6$ cycles/sec.
*   Bus Capacity = 1 Byte per cycle.

**Step-by-Step Solution:**
1.  **Bus Capacity in Bytes:**
    Since 1 cycle transfers 1 Byte, Max Rate = $5 \times 10^6$ Bytes/sec.

2.  **Required Rate by DMA:**
    $2 \times 10^6$ Bytes/sec.

3.  **Percentage of Cycles Stolen:**
    $\% \text{ Blocked} = \frac{\text{Required Rate}}{\text{Max Bus Rate}} \times 100$
    $\% \text{ Blocked} = \frac{2 \times 10^6}{5 \times 10^6} \times 100$
    $\% \text{ Blocked} = 0.4 \times 100 = 40\%$

**Final Answer:**
The CPU is blocked for **40%** of the time.

---

## Topic 4: Asynchronous Communication

### Problem 5: Transmission Efficiency & Rate
**Statement:**  
An asynchronous serial link transmits characters with 1 Start bit, 7 Data bits, 1 Parity bit, and 2 Stop bits. The Baud rate is 9600 baud.
a) What is the total character length?
b) What is the efficiency?
c) What is the effective data rate (characters per second)?

**Step-by-Step Solution:**

**a) Total Character Length:**
*   Total Bits = Start + Data + Parity + Stop
*   Total Bits = $1 + 7 + 1 + 2 = 11 \text{ bits}$.

**b) Efficiency:**
*   Useful Bits = Data Bits = 7.
*   $\eta = \frac{7}{11} \times 100 \approx 63.63\%$.

**c) Effective Data Rate:**
*   Link Speed = 9600 bits per second.
*   Characters per second (cps) = $\frac{\text{Link Speed}}{\text{Bits per Character}}$
*   $cps = \frac{9600}{11} \approx 872.72 \text{ cps}$.

**Final Answer:**
a) 11 bits
b) 63.63%
c) ~872 chars/sec

---

## Topic 5: Memory Expansion

### Problem 6: Designing Memory Banks
**Statement:**  
Construct a 4K $\times$ 16 memory using 1K $\times$ 8 RAM chips. How many chips are needed and how are they arranged?

**Given Data:**
*   Target Memory: 4K words, 16-bit word size.
*   Available Chip: 1K words, 8-bit word size.

**Step-by-Step Solution:**

**Step 1: Calculate Total Chips Required**
*   Total Capacity Needed = $4K \times 16 \text{ bits} = 64 \text{ Kbits}$.
*   Chip Capacity = $1K \times 8 \text{ bits} = 8 \text{ Kbits}$.
*   No. of Chips = $\frac{64}{8} = 8 \text{ chips}$.

**Step 2: Horizontal Arrangement (Word Size)**
*   Target Width = 16 bits. Chip Width = 8 bits.
*   Chips per row = $\frac{16}{8} = 2$. (This forms a 1K $\times$ 16 bank).

**Step 3: Vertical Arrangement (Address Space)**
*   Target Depth = 4K. Chip Depth = 1K.
*   Number of Rows = $\frac{4K}{1K} = 4$.

**Final Answer:**
*   **Total Chips:** 8.
*   **Arrangement:** 4 rows (banks) of 2 chips each.
*   **Decoder:** A 2-to-4 decoder is needed to select one of the 4 rows (using the top 2 address bits).

---

## Topic 6: Set Associative Cache

### Problem 7: 2-Way Set Associative Cache
**Statement:**  
A system has a 32-bit address space. The cache is 2-way set associative with 64 KB total capacity and a block size of 32 bytes. Calculate:
a) Number of cache blocks
b) Number of sets
c) Bits required for Tag, Set Index, and Block Offset

**Given Data:**
*   Address Width = 32 bits
*   Cache Size = 64 KB = $2^{16}$ bytes
*   Block Size = 32 bytes = $2^5$ bytes
*   Associativity = 2-way

**Step-by-Step Solution:**

**a) Number of Cache Blocks:**
*   Total Blocks = $\frac{\text{Cache Size}}{\text{Block Size}} = \frac{64K}{32} = 2K = 2048$ blocks.

**b) Number of Sets:**
*   For 2-way set associative, each set contains 2 blocks.
*   Number of Sets = $\frac{\text{Total Blocks}}{2} = \frac{2048}{2} = 1024 = 2^{10}$ sets.

**c) Address Bit Distribution:**
*   **Block Offset Bits:** $\log_2(32) = 5$ bits.
*   **Set Index Bits:** $\log_2(1024) = 10$ bits.
*   **Tag Bits:** $32 - (10 + 5) = 17$ bits.

**Final Answer:**
a) 2048 blocks
b) 1024 sets
c) Tag = 17 bits, Set Index = 10 bits, Offset = 5 bits

---

## Topic 7: Instruction Addressing

### Problem 8: Multiple Addressing Modes
**Statement:**  
An instruction at address 1000 contains the operand field value 200. Register R1 contains 400. For each addressing mode, calculate the effective address:
a) Immediate
b) Direct
c) Indirect (Memory[200] = 500)
d) Register Indirect
e) Indexed (Base=200, Index=R1)

**Step-by-Step Solution:**

**a) Immediate Mode:**
*   Operand IS the value: EA = Not applicable (value = 200)

**b) Direct Mode:**
*   Operand field is the address: EA = 200

**c) Indirect Mode:**
*   Operand points to address containing actual address
*   EA = Memory[200] = 500

**d) Register Indirect Mode:**
*   Register contains the address
*   EA = [R1] = 400

**e) Indexed Mode:**
*   EA = Base + Index = 200 + 400 = 600

**Final Answer:**
a) Value = 200 (not an address)
b) EA = 200
c) EA = 500
d) EA = 400
e) EA = 600

---

## Topic 8: Interrupt Priority and Latency

### Problem 9: Interrupt Service Time
**Statement:**  
A system has three interrupt sources with priorities: Device A (highest), Device B (medium), Device C (lowest). Their ISR execution times are: A=20μs, B=50μs, C=100μs. Device C raises an interrupt. After 30μs, Device A raises an interrupt. After another 10μs, Device B raises an interrupt. When will Device C's ISR complete?

**Step-by-Step Solution:**

**Timeline:**
1.  $t=0$: Device C interrupt starts, begins ISR_C (100μs needed)
2.  $t=30$μs: Device A interrupts (higher priority)
    *   ISR_C suspended at 30μs completed
    *   ISR_A starts (20μs)
3.  $t=50$μs: ISR_A completes
    *   Before resuming ISR_C, Device B interrupt pending
    *   ISR_B starts (50μs)
4.  $t=100$μs: ISR_B completes
    *   Resume ISR_C (70μs remaining)
5.  $t=170$μs: ISR_C completes

**Final Answer:**
Device C's ISR completes at **t = 170μs**.

**Key Concept:** Higher priority interrupts can preempt lower priority ISRs.

---

## Topic 9: Bus Timing and Transfer Rate

### Problem 10: Synchronous Bus Transfer
**Statement:**  
A synchronous bus operates at 100 MHz. Each memory read cycle requires 4 bus clock cycles (address setup, data access, data transfer, bus release). The data bus is 64 bits wide. Calculate:
a) Time per memory read
b) Maximum data transfer rate in MB/s
c) How long to read 1 MB of data

**Step-by-Step Solution:**

**a) Time per Memory Read:**
*   Bus period = $\frac{1}{100 \text{ MHz}} = 10$ ns
*   Time per read = $4 \times 10$ ns = 40 ns

**b) Maximum Transfer Rate:**
*   Reads per second = $\frac{1}{40 \text{ ns}} = 25$ million reads/sec
*   Data per read = 64 bits = 8 bytes
*   Transfer rate = $25 \times 10^6 \times 8$ bytes/sec = 200 MB/s

**c) Time to Read 1 MB:**
*   Number of reads = $\frac{1 \text{ MB}}{8 \text{ bytes}} = \frac{2^{20}}{8} = 131,072$ reads
*   Total time = $131,072 \times 40$ ns = 5.24 ms

**Final Answer:**
a) 40 ns per read
b) 200 MB/s
c) 5.24 milliseconds

---

## Topic 10: Cache Performance Comparison

### Problem 11: Two-Level Cache Analysis
**Statement:**  
A system has L1 and L2 caches with main memory. Access times and hit rates:
*   L1: 2 ns, 95% hit rate
*   L2: 10 ns, 85% hit rate (when L1 misses)
*   Main Memory: 100 ns

Calculate:
a) Average access time with only L1
b) Average access time with L1 and L2
c) Performance improvement

**Step-by-Step Solution:**

**a) With Only L1:**
$AMAT_1 = H_{L1} \times T_{L1} + (1-H_{L1}) \times (T_{L1} + T_{mem})$
$AMAT_1 = 0.95 \times 2 + 0.05 \times (2 + 100)$
$AMAT_1 = 1.9 + 5.1 = 7.0$ ns

**b) With L1 and L2:**
*   L1 hit: 95% → 2 ns
*   L1 miss, L2 hit: 5% × 85% = 4.25% → 2 + 10 = 12 ns
*   L1 miss, L2 miss: 5% × 15% = 0.75% → 2 + 10 + 100 = 112 ns

$AMAT_2 = 0.95 \times 2 + 0.0425 \times 12 + 0.0075 \times 112$
$AMAT_2 = 1.9 + 0.51 + 0.84 = 3.25$ ns

**c) Performance Improvement:**
$\text{Speedup} = \frac{AMAT_1}{AMAT_2} = \frac{7.0}{3.25} = 2.15$

**Final Answer:**
a) 7.0 ns (L1 only)
b) 3.25 ns (L1 + L2)
c) 2.15× faster with L2 cache

---

## Topic 11: Pipelining and CPI

### Problem 12: Pipeline Speedup
**Statement:**  
A non-pipelined processor executes an instruction in 5 stages, each taking 10 ns (total 50 ns per instruction). If the same processor is pipelined with 5 stages:
a) What is the clock cycle time?
b) What is the speedup for 100 instructions?
c) What is the CPI (Cycles Per Instruction)?

**Step-by-Step Solution:**

**a) Clock Cycle Time:**
*   In pipelined design, clock = slowest stage = 10 ns

**b) Speedup for 100 Instructions:**
*   **Non-pipelined time:**
    *   $T_{np} = 100 \times 50$ ns = 5000 ns
*   **Pipelined time:**
    *   Fill pipeline: 5 cycles (5 × 10 = 50 ns)
    *   Subsequent instructions: 95 cycles (one per cycle)
    *   $T_p = (5 + 95) \times 10$ ns = 1000 ns
*   **Speedup:** $S = \frac{5000}{1000} = 5$

**c) CPI:**
*   In ideal pipeline, CPI = 1 (one instruction completes per cycle)
*   With n stages and k instructions: Effective CPI ≈ 1 (for large k)

**Final Answer:**
a) 10 ns clock cycle
b) 5× speedup
c) CPI ≈ 1

**Note:** Real pipelines have hazards (structural, data, control) that increase effective CPI.

---

 
