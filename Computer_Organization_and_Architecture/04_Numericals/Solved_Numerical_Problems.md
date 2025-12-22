# Solved Numerical Problems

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

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter-Wise Numericals](Chapter_Wise_Numericals.md) | [🏠 Table of Contents](../README.md) | [Next: Tricks, Tips and Common Mistakes ➡️](Tricks_Tips_and_Common_Mistakes.md)

</div>
