# Formula Sheet: Computer Organization and Architecture
## 📚 Navigation

<div align="center">

⬅️ Previous: *None* | [🏠 Table of Contents](../README.md) | [Next: Chapter-Wise Numericals ➡️](Chapter_Wise_Numericals.md)

</div>
## 1. Memory Organization & Cache Memory

### Average Memory Access Time (AMAT)
**Formula:**  
$AMAT = H \times T_c + (1 - H) \times (T_c + T_m)$  
*Ideally written as:*  
$AMAT = T_c + (1 - H) \times T_{miss\_penalty}$

**Variables:**
*   $H$: Hit Ratio (0 to 1)
*   $(1-H)$: Miss Ratio
*   $T_c$: Cache Access Time
*   $T_m$: Main Memory Access Time
*   $T_{miss\_penalty}$: Time to fetch block from Main Memory ($T_m$ + overhead, often approximated as $T_m$)

**Application:** Used to calculate the effective performance of the memory hierarchy.

---

### Cache Mapping Address Interpretation

#### A. Direct Mapping
**Formula:**  
$\text{Physical Address} = \text{Tag Bits} + \text{Line (Index) Bits} + \text{Byte (Block) Offset Bits}$

**Calculations:**
*   $\text{Block Offset Bits} = \log_2(\text{Block Size})$
*   $\text{Line Bits} = \log_2(\text{Number of Cache Lines})$
*   $\text{Tag Bits} = \text{Address Width} - (\text{Line Bits} + \text{Offset Bits})$

#### B. Fully Associative Mapping
**Formula:**  
$\text{Physical Address} = \text{Tag Bits} + \text{Byte Offset Bits}$

**Calculations:**
*   $\text{Block Offset Bits} = \log_2(\text{Block Size})$
*   $\text{Tag Bits} = \text{Address Width} - \text{Offset Bits}$

#### C. k-Way Set Associative Mapping
**Formula:**  
$\text{Physical Address} = \text{Tag Bits} + \text{Set Bits} + \text{Byte Offset Bits}$

**Calculations:**
*   $\text{Number of Sets} = \frac{\text{Number of Cache Lines}}{k}$
*   $\text{Set Bits} = \log_2(\text{Number of Sets})$
*   $\text{Tag Bits} = \text{Address Width} - (\text{Set Bits} + \text{Offset Bits})$

---

### Memory Expansion (Chip Calculation)
**Formula:**  
$\text{Number of Chips} = \frac{\text{Total Memory Required}}{\text{Capacity of Single Chip}}$

**Arrangement:**
*   **Horizontal (Word Size Expansion):** $\text{Chips} = \frac{\text{Target Data Bus Width}}{\text{Chip Data Width}}$
*   **Vertical (Address Space Expansion):** $\text{Chips} = \frac{\text{Target Address Space}}{\text{Chip Address Space}}$

---

## 2. Addressing Modes (Effective Address)

### PC Relative Addressing
**Formula:**  
$EA = PC_{next} + \text{Offset}$

**Variables:**
*   $EA$: Effective Address (Target Address)
*   $PC_{next}$: Content of Program Counter (Address of *next* instruction)
*   $\text{Offset}$: Signed displacement value in the instruction

### Base Register / Indexed Addressing
**Formula:**  
$EA = \text{Content of Register} + \text{Displacement}$

**Application:** Used for array access (Index mode) or relocatable code (Base mode).

---

## 3. Input/Output & DMA

### DMA Bus Utilization (Cycle Stealing)
**Formula:**  
$\% \text{ CPU Blocking} = \frac{\text{Data Transfer Rate (DMA)}}{\text{Bus Clock Speed}} \times 100$

**Variables:**
*   **Transfer Rate:** Words per second requested by I/O.
*   **Bus Speed:** Maximum words per second the bus can handle.

### Burst Mode Block Transfer Time
**Formula:**  
$T_{total} = T_{setup} + (N \times T_{transfer}) + T_{release}$

**Variables:**
*   $T_{setup}$: Time to grant bus/initialize DMA.
*   $N$: Number of words in the block.
*   $T_{transfer}$: Time to transfer one word.

---

## 4. Data Communication & Interfaces

### Asynchronous Data Transfer Efficiency
**Formula:**  
$\eta = \frac{\text{Data Bits}}{\text{Total Frame Bits}} \times 100$

**Total Frame Bits:**
$\text{Start Bit} + \text{Data Bits} + \text{Parity Bit (if any)} + \text{Stop Bits}$

**Application:** Calculating "useful" throughput in UART/Serial communication.

### Baud Rate vs. Bit Rate
**Formula:**  
$\text{Bit Rate} = \text{Baud Rate} \times \log_2(L)$

**Variables:**
*   **Bit Rate:** Bits per second (bps).
*   **Baud Rate:** Symbols (signal changes) per second.
*   **L:** Number of signal levels (e.g., if voltage can be 0V, 2V, 4V, 6V, then $L=4$).

### Bus Bandwidth
**Formula:**  
$\text{Bandwidth} = \text{Bus Width (bytes)} \times \text{Frequency (Hz)}$

**Alternatively:**
$\text{Bandwidth} = \frac{\text{Data Transferred}}{\text{Time Taken}}$

---

## 5. Control Unit (Micro-programming)

### Control Word Size (Horizontal/Vertical)
**General Formula:**  
$\text{Control Word Bits} = \text{Flags} + \text{Branch Addr} + \text{Control Fields}$

**Encoded Field (Vertical) Calculation:**
$\text{Bits Needed} = \lceil \log_2(\text{Number of Micro-operations}) \rceil$

**Application:** Determining the width of the Control Memory (ROM).

### Control Memory Size
**Formula:**  
$\text{Size} = 2^{\text{Address Bits}} \times \text{Control Word Width}$

---

## 6. Performance Metrics

### CPU Performance
**Formula:**  
$\text{CPU Time} = \text{Instruction Count} \times \text{CPI} \times \text{Clock Cycle Time}$

**CPI (Cycles Per Instruction):**  
$\text{CPI} = \frac{\text{Total Cycles}}{\text{Instruction Count}}$

**MIPS (Million Instructions Per Second):**  
$\text{MIPS} = \frac{\text{Clock Rate}}{\text{CPI} \times 10^6}$

**Speedup:**  
$S = \frac{\text{Execution Time}_{\text{old}}}{\text{Execution Time}_{\text{new}}}$

### Amdahl's Law
**Formula:**  
$S_{\text{overall}} = \frac{1}{(1-f) + \frac{f}{S_f}}$

**Variables:**
*   $f$: Fraction of code that is enhanced/parallelized
*   $S_f$: Speedup of the enhanced portion
*   Maximum speedup is limited by the unenhanced portion

---

## 7. Pipeline Performance

### Pipeline Speedup
**Formula (Ideal):**  
$S = \frac{k \times n}{k + (n-1)}$

**For large n:**  
$S \approx k$ (number of stages)

**Variables:**
*   $k$: Number of pipeline stages
*   $n$: Number of instructions

### Pipeline Throughput
**Formula:**  
$\text{Throughput} = \frac{1}{\text{Clock Cycle Time}}$ instructions/time

### Pipeline Efficiency
**Formula:**  
$\eta = \frac{\text{Actual Throughput}}{\text{Ideal Throughput}} \times 100$

---

## 8. Instruction Format

### Opcode and Address Bits
**Formula:**  
$\text{Instruction Width} = \text{Opcode Bits} + (\text{Address Bits} \times \text{Number of Addresses})$

### Maximum Instructions
**Formula:**  
$\text{Max Instructions} = 2^{\text{Opcode Bits}}$

### Memory Addressability
**Formula:**  
$\text{Max Locations} = 2^{\text{Address Field Bits}}$

---

## 9. Number Representation

### Sign-Magnitude Range
**Formula:**  
$\text{Range} = -(2^{n-1} - 1) \text{ to } +(2^{n-1} - 1)$

### 2's Complement Range
**Formula:**  
$\text{Range} = -2^{n-1} \text{ to } +(2^{n-1} - 1)$

### Overflow Detection
**Signed Overflow:**  
Carry into sign bit $\neq$ Carry out of sign bit

---

## 10. Virtual Memory

### Page Table Size
**Formula:**  
$\text{Page Table Size} = \text{Number of Pages} \times \text{Entry Size}$

**Number of Pages:**  
$= \frac{\text{Virtual Address Space}}{\text{Page Size}}$

### Effective Access Time with TLB
**Formula:**  
$EAT = H_{TLB} \times (T_{TLB} + T_{mem}) + (1-H_{TLB}) \times (T_{TLB} + T_{PT} + T_{mem})$

**Variables:**
*   $H_{TLB}$: TLB hit ratio
*   $T_{TLB}$: TLB access time
*   $T_{PT}$: Page table access time  
*   $T_{mem}$: Memory access time

### Multi-Level Paging
**Formula (Two-Level):**  
$EAT = T_{TLB} + T_{L1} + T_{L2} + T_{mem}$ (worst case)

---

## 11. Hard Disk Performance

### Average Access Time
**Formula:**  
$T_{access} = T_{seek} + T_{rotation} + T_{transfer}$

**Average Rotational Latency:**  
$T_{rotation} = \frac{1}{2 \times \text{RPM}/60}$ seconds

**Transfer Time:**  
$T_{transfer} = \frac{\text{Data Size}}{\text{Transfer Rate}}$

### Disk Capacity
**Formula:**  
$\text{Capacity} = \text{Tracks} \times \text{Sectors per Track} \times \text{Bytes per Sector} \times \text{Surfaces}$

---

## 12. Additional Important Formulas

### Hamming Code
**Minimum Parity Bits:**  
$2^r \geq m + r + 1$
*   $r$: parity bits, $m$: data bits

### RAID Performance
**RAID 0 (Striping):**  
$\text{Speed} = n \times \text{Single Disk Speed}$

**RAID 1 (Mirroring):**  
$\text{Read Speed} = 2 \times \text{Single Disk}$  
$\text{Write Speed} = \text{Single Disk Speed}$

### Interrupt Overhead
**CPU Utilization with Interrupts:**  
$\text{Utilization} = 1 - \frac{\text{Interrupt Rate} \times \text{ISR Time}}{\text{Total Time}}$

---

## Quick Reference Table

| **Formula Type** | **Key Formula** | **Usage** |
|:-----------------|:----------------|:----------|
| Memory Address | $2^n$ bytes | Max addressable with n-bit address |
| Cache AMAT | $T_c + (1-H) \times T_m$ | Average memory access time |
| DMA Blocking | $(Rate_{DMA} / Rate_{Bus}) \times 100$ | CPU blocking percentage |
| Serial Efficiency | $(Data / Total) \times 100$ | Useful data percentage |
| Speedup | $T_{old} / T_{new}$ | Performance improvement |
| CPI | $Cycles / Instructions$ | Average cycles per instruction |
| Pipeline Speedup | $k$ (for large n) | Theoretical maximum speedup |

---

 
