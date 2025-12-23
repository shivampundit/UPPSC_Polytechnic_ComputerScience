# Chapter-Wise Practice Numericals

## Chapter 1: Bus & Memory Transfer
**Level: Easy**
1. A system has a 32-bit Address Bus and a 16-bit Data Bus. What is the maximum addressable memory size in Bytes?
2. If a memory transfer requires 4 clock cycles and the bus clock is 200 MHz, what is the data transfer rate in MB/s for a 32-bit bus?

**Level: Medium**
3. Design a common bus system for four 4-bit registers (A, B, C, D) using Multiplexers. Specify the size and number of MUXes required.
4. Calculate the required bandwidth of a bus that must support a video stream of 1024x768 pixels at 60 fps with 24-bit color depth.

**Level: Exam-Style**
5. A bus uses a "Handshake" protocol. The sender asserts 'Request' at $t=0$. The wire delay is 5 ns. The receiver takes 10 ns to process and assert 'Acknowledge'. When does the sender receive the acknowledgment?

## Chapter 2: Processor & Addressing Modes
**Level: Easy**
1. An instruction is stored at address 300. It contains the value 50. If the addressing mode is "Direct", what is the effective address?
2. A stack pointer contains 500. A PUSH operation decrements the SP. What is the value of SP after 3 PUSH operations?

**Level: Medium**
3. In "Indexed Addressing", the Index Register contains 20 and the instruction contains address 500. If the instruction is `LOAD R1, 500(XR)`, what memory address is accessed?
4. A CPU uses 3-address instructions. The instruction length is 32 bits. Addresses are 8 bits each. How many bits are available for the Opcode?

**Level: Exam-Style**
5. Compare the code size (in bytes) for calculating `A = B + C` using: (a) 3-Address Machine, (b) 1-Address (Accumulator) Machine, (c) 0-Address (Stack) Machine. Assume opcode is 1 byte and addresses are 2 bytes.

## Chapter 3: Memory Organization (Cache)
**Level: Easy**
1. A main memory has 1 MB capacity. The block size is 16 bytes. How many blocks are there in main memory?
2. A Direct Mapped cache has 128 lines. To which line does the memory block address `1234` map? (Hint: $1234 \pmod{128}$).

**Level: Medium**
3. A 4-way Set Associative cache has 64 KB size and 32-byte blocks. The system uses 32-bit physical addresses. Calculate the size of the Tag field.
4. Calculate AMAT if Hit time = 5ns, Miss Penalty = 100ns, and Hit Rate = 95%.

**Level: Exam-Style**
5. Consider a Fully Associative cache with 512 lines. The tag directory memory size is $512 \times 20$ bits. What is the size of the physical address space if the block size is 64 bytes?

## Chapter 4: I/O & DMA
**Level: Easy**
1. A UART transmits at 9600 baud. How long does it take to transmit 1 KB of data (using 8N1 format)?
2. A DMA controller transfers 16-bit words. If the Byte Count register is set to 2048, how many bytes are transferred?

**Level: Medium**
3. A device generates an interrupt every 1 ms. The ISR takes 50 $\mu$s to execute. What percentage of CPU time is spent handling interrupts?
4. In Cycle Stealing mode, a DMA device requests transfer of 1 word every 4 $\mu$s. If the CPU bus cycle is 1 $\mu$s, calculate the CPU slowdown percentage.

**Level: Exam-Style**
5. A hard disk has a Seek Time of 10 ms, Rotational Latency of 5 ms, and Transfer Rate of 50 MBps. How long does it take to read a 1 MB file? (Ignore controller overhead).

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

## 📚 Navigation

<div align="center">

[⬅️ Previous: Formula Sheet](Formula_Sheet.md) | [🏠 Table of Contents](../README.md) | [Next: Solved Numerical Problems ➡️](Solved_Numerical_Problems.md)

</div>
