# Formula Sheet: Computer Organization and Architecture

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

## 📚 Navigation

<div align="center">

⬅️ Previous: *None* | [🏠 Table of Contents](../README.md) | [Next: Chapter-Wise Numericals ➡️](Chapter_Wise_Numericals.md)

</div>
