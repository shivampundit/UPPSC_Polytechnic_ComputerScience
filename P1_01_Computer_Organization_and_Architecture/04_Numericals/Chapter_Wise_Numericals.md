# Chapter-Wise Practice Numericals

**Format:** MCQ-style numerical problems with options and concise solutions. For detailed derivations, see [Solved Numerical Problems](Solved_Numerical_Problems.md).

## 📚 Navigation

<div align="center">

[⬅️ Previous: Formula Sheet](Formula_Sheet.md) | [🏠 Table of Contents](../README.md) | [Next: Solved Numerical Problems ➡️](Solved_Numerical_Problems.md)
</div>

## Chapter 1: Bus & Memory Transfer
Q1. A system has a 32-bit Address Bus and a 16-bit Data Bus. What is the maximum addressable memory size in Bytes?
- A) 64 KB
- B) 1 GB
- C) 4 GB
- D) 16 GB
- Correct Answer: C
- Solution: Address space = $2^{32}$ Bytes ≈ 4 GB.

Q2. If a memory transfer requires 4 clock cycles and the bus clock is 200 MHz, what is the data transfer rate in MB/s for a 32-bit bus?
- A) 50 MB/s
- B) 100 MB/s
- C) 200 MB/s
- D) 400 MB/s
- Correct Answer: C
- Solution: Transfers/sec = $200\,\text{MHz} / 4 = 50\,\text{M}$. Each transfer = 4 Bytes ⇒ $50\,\text{M} \times 4 = 200\,\text{MB/s}$.

Q3. For a common bus connecting four 4-bit registers (A, B, C, D) using multiplexers, how many and what size MUXes are required?
- A) 1 of 4×1 MUX
- B) 4 of 4×1 MUX (one per bit)
- C) 8 of 2×1 MUX
- D) 16 of 2×1 MUX
- Correct Answer: B
- Solution: One 4×1 MUX per bus line (4 bits) → 4 multiplexers total.

Q4. Required bandwidth to support a 1024×768@60 fps video stream with 24-bit color?
- A) ~72 MB/s
- B) ~90 MB/s
- C) ~135 MB/s
- D) ~200 MB/s
- Correct Answer: C
- Solution: Pixels/sec = $1024\times768\times60 = 47{,}185{,}920$. Bytes/sec = $\times 3 = 141{,}557{,}760 \approx 135\,\text{MiB/s}$.

Q5. Handshake: Request at $t=0$, wire delay = 5 ns, receiver processing = 10 ns. When does sender see Acknowledge?
- A) 10 ns
- B) 15 ns
- C) 20 ns
- D) 25 ns
- Correct Answer: C
- Solution: Request reaches receiver at 5 ns; ACK asserted at 15 ns; returns to sender at 20 ns.

## Chapter 2: Processor & Addressing Modes
Q1. Instruction at address 300 contains value 50. With Direct addressing, what is the effective address?
- A) 50
- B) 300
- C) 350
- D) 500
- Correct Answer: A
- Solution: Direct mode uses the operand as the effective address.

Q2. Stack pointer SP=500; PUSH decrements SP. What is SP after 3 PUSH operations?
- A) 503
- B) 500
- C) 497
- D) 493
- Correct Answer: C
- Solution: Each PUSH: SP = SP - 1 ⇒ $500 - 3 = 497$.

Q3. Indexed addressing: Index Register=20, base address=500. `LOAD R1, 500(XR)` accesses which address?
- A) 500
- B) 520
- C) 20
- D) 480
- Correct Answer: B
- Solution: Effective Address = Base + Index = $500 + 20 = 520$.

Q4. 3-address instruction length = 32 bits; each address = 8 bits. Opcode bits?
- A) 6 bits
- B) 8 bits
- C) 10 bits
- D) 12 bits
- Correct Answer: B
- Solution: Opcode = $32 - (3 \times 8) = 8$ bits.

Q5. Code size for `A = B + C` (Opcode=1 byte, address=2 bytes): 3-address vs 1-address vs 0-address (stack)?
- A) 3-addr: 6 bytes; 1-addr: 9 bytes; 0-addr: 10 bytes
- B) 3-addr: 7 bytes; 1-addr: 9 bytes; 0-addr: 10 bytes
- C) 3-addr: 9 bytes; 1-addr: 7 bytes; 0-addr: 10 bytes
- D) 3-addr: 7 bytes; 1-addr: 7 bytes; 0-addr: 7 bytes
- Correct Answer: B
- Solution: 3-addr: 1+3×2=7 bytes; 1-addr: LOAD B, ADD C, STORE A → 3×(1+2)=9 bytes; 0-addr: PUSH B, PUSH C (3+3), ADD (1), POP A (3) → 10 bytes.

## Chapter 3: Memory Organization (Cache)
Q1. A main memory has 1 MB capacity. The block size is 16 bytes. How many blocks are there in main memory?
- A) 4,096
- B) 65,536
- C) 262,144
- D) 1,048,576
- Correct Answer: B
- Solution: $\frac{1{,}048{,}576\,\text{Bytes}}{16\,\text{Bytes}} = 65{,}536$ blocks.

Q2. A Direct Mapped cache has 128 lines. To which line does the memory block address 1234 map?
- A) 26
- B) 82
- C) 96
- D) 104
- Correct Answer: B
- Solution: $1234 \bmod 128 = 82$.

Q3. A 4-way Set Associative cache has 64 KB size and 32-byte blocks (32-bit addresses). What is the Tag field size?
- A) 12 bits
- B) 15 bits
- C) 18 bits
- D) 20 bits
- Correct Answer: C
- Solution: Blocks $= \frac{64\,\text{KB}}{32} = 2048$; Sets $= \frac{2048}{4} = 512$ ⇒ Set bits $= \log_2 512 = 9$; Offset bits $= \log_2 32 = 5$; Tag $= 32 - (9 + 5) = 18$ bits.

Q4. AMAT if Hit time = 5 ns, Miss Penalty = 100 ns, Hit Rate = 95%?
- A) 5 ns
- B) 10 ns
- C) 9 ns
- D) 10.25 ns
- Correct Answer: D
- Solution: $AMAT = T_c + (1-H)\times T_{miss\_penalty} = 5 + 0.05\times 100 = 10.25\,\text{ns}$.

Q5. Fully Associative cache with 512 lines; tag directory = $512 \times 20$ bits; block size 64 bytes. Physical address width?
- A) 20 bits
- B) 26 bits
- C) 32 bits
- D) 36 bits
- Correct Answer: B
- Solution: Offset $= \log_2 64 = 6$; Tag $= 20$ ⇒ Address $= 20 + 6 = 26$ bits.

## Chapter 4: I/O & DMA
Q1. A UART transmits at 9600 baud (8N1: 8 data, 1 start, 1 stop). Time to transmit 1 KB?
- A) ~0.85 s
- B) ~1.07 s
- C) ~1.20 s
- D) ~1.50 s
- Correct Answer: B
- Solution: 10 bits/byte ⇒ $1024 \times 10 = 10240$ bits; Time $= \frac{10240}{9600} \approx 1.067\,\text{s}$.

Q2. DMA transfers 16-bit words; Byte Count register = 2048. How many bytes are transferred?
- A) 1024 bytes
- B) 2048 bytes
- C) 4096 bytes
- D) 8192 bytes
- Correct Answer: B
- Solution: Byte Count directly specifies bytes; 2048 bytes transferred.

Q3. Interrupt every 1 ms; ISR takes 50 $\mu$s. CPU time spent handling interrupts?
- A) 2.5%
- B) 5%
- C) 10%
- D) 20%
- Correct Answer: B
- Solution: $\frac{50\,\mu s}{1000\,\mu s} \times 100 = 5\%$ per period.

Q4. Cycle Stealing: DMA requests 1 word every 4 $\mu$s; CPU bus cycle = 1 $\mu$s. CPU slowdown?
- A) 10%
- B) 20%
- C) 25%
- D) 50%
- Correct Answer: C
- Solution: One cycle stolen per 4 $\mu$s ⇒ $\frac{1}{4} = 25\%$ of cycles unavailable to CPU.

Q5. Disk: Seek=10 ms, Rotational=5 ms, Transfer=50 MB/s for 1 MB file. Total time?
- A) 15 ms
- B) 25 ms
- C) 35 ms
- D) 45 ms
- Correct Answer: C
- Solution: Transfer $= \frac{1\,\text{MB}}{50\,\text{MB/s}} = 0.02\,\text{s} = 20\,\text{ms}$; Total $= 10 + 5 + 20 = 35\,\text{ms}$.

## Chapter 5: Control Unit & Micro-programming
**Level: Easy**
1. A micro-instruction has 64 control signals. If horizontal micro-programming is used, how many bits are needed for the control field?
2. If vertical micro-programming is used for the above (assuming fully encoded), how many bits are needed?

**Level: Medium**
3. A Control Memory has 4096 words of 24 bits each.
    a) How many bits are in the Control Address Register (CAR)?
    b) How many bits are in the Control Data Register (CDR)?

**Level: Exam-Style**
4. A processor has 50 instructions. The micro-operation sequence length varies from 5 to 20 micro-instructions. What is the minimum size of the Control Memory (in words) to accommodate all instructions?

---

## Chapter 6: Number Systems and Arithmetic

**Level: Easy**
1. Convert decimal 156 to binary and hexadecimal.
2. Find the 2's complement of binary number 10110101.
3. Add binary numbers: 1011 + 1101. Show any carry/overflow.

**Level: Medium**
4. Perform subtraction using 2's complement: 45 - 27 (use 8-bit representation).
5. Multiply binary numbers using Booth's algorithm: 0110 × 0011.
6. A system uses 16-bit 2's complement. What is the range of representable numbers?

**Level: Exam-Style**
7. Detect overflow in the following 8-bit signed additions:
   a) 01110101 + 00011010
   b) 10101100 + 11010110
8. Design a 4-bit binary adder-subtractor circuit. Explain the role of the mode control bit.

---

## Chapter 7: Pipelining

**Level: Easy**
1. A 5-stage pipeline has stage delays: 8ns, 10ns, 12ns, 9ns, 11ns. What should be the clock period?
2. Calculate the speedup of a 4-stage pipeline processing 20 instructions.

**Level: Medium**
3. A pipeline has 6 stages. Without pipelining, each instruction takes 60ns. With pipelining, what is the throughput improvement for 100 instructions?
4. Identify the type of hazard: Instruction 2 needs the result computed by Instruction 1.

**Level: Exam-Style**
5. A pipeline has structural hazard due to single memory. Calculate the performance loss if 30% of instructions need memory access.
6. Given a sequence of instructions with data dependencies, draw the pipeline timing diagram and identify stalls.

---

## Chapter 8: RISC vs CISC

**Level: Easy**
1. List 3 characteristics each of RISC and CISC architectures.
2. Which uses microprogrammed control unit: RISC or CISC?

**Level: Medium**
3. Compare the execution of operation `C = A + B` in:
   a) RISC with load/store architecture
   b) CISC with memory-to-memory operations
4. Why do RISC processors typically have more registers than CISC?

**Level: Exam-Style**
5. Calculate code density (bytes per program) for computing `D = (A + B) × (C - E)` using:
   a) 3-address CISC (4-byte instructions)
   b) RISC load-store (4-byte instructions, register-register ops)
6. Analyze power consumption tradeoffs between RISC and CISC for mobile devices.

---

## Chapter 9: Virtual Memory

**Level: Easy**
1. A system uses 32-bit virtual addresses and 4 KB pages. How many pages are in the virtual address space?
2. Calculate the size of a single-level page table if each entry is 4 bytes (use data from Q1).

**Level: Medium**
3. A TLB has 95% hit rate, TLB access time is 5ns, memory access time is 100ns. Calculate effective access time.
4. A two-level page table has:
   - Level 1: 1024 entries
   - Level 2: 1024 entries per table  
   - Page size: 4 KB
   What is the virtual address space size?

**Level: Exam-Style**
5. Design a three-level page table for 64-bit virtual addressing with 4 KB pages. Determine bits for each level if evenly distributed.
6. Compare TLB performance:
   - System A: 99% hit rate, 10ns TLB, 80ns memory
   - System B: 95% hit rate, 5ns TLB, 60ns memory
   Which is faster?

---

## Chapter 10: Multiprocessor Systems

**Level: Easy**
1. Differentiate between tightly coupled and loosely coupled multiprocessor systems.
2. What is cache coherency problem in multiprocessor systems?

**Level: Medium**
3. A 4-processor system uses snoopy cache protocol. Processor P1 writes to address X. Describe the steps.
4. Calculate speedup using Amdahl's law: 90% code parallelizable, 8 processors.

**Level: Exam-Style**
5. Compare MESI and MSI cache coherence protocols for the following access pattern:
   - P1 reads X
   - P2 reads X
   - P3 writes X
   - P1 reads X again
6. Design a bus-based multiprocessor with 4 CPUs, shared memory, and cache coherence. Show interconnection.

---

 
