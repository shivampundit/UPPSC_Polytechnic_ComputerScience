# Chapter 13: Memory Organization - MCQs

## Level 1: Basic / Conceptual

**Q1. Which principle explains why Cache memory is effective despite being much smaller than Main Memory?**

A. Principle of Relativity  
B. Principle of Locality of Reference  
C. Principle of Superposition  
D. Principle of Parallelism

**Correct Answer:** B  
**Explanation:**  
The **Principle of Locality of Reference** states that programs tend to access a small portion of their address space at any given time.
*   **Temporal Locality:** Same data reused (loops).
*   **Spatial Locality:** Nearby data accessed (arrays).
This allows the small cache to satisfy most requests [web:304][web:307].  
**Difficulty Level:** Easy

---

**Q2. In which Cache Mapping technique can a block of main memory be placed in **any** cache line?**

A. Direct Mapping  
B. Set-Associative Mapping  
C. Fully Associative Mapping  
D. Indexed Mapping

**Correct Answer:** C  
**Explanation:**  
In **Fully Associative Mapping**, there are no restrictions. A block from RAM can occupy any available slot in the cache. This offers the best hit rate but requires expensive parallel search hardware (comparators) [web:298][web:308].  
**Difficulty Level:** Easy

---

**Q3. Virtual Memory allows the execution of processes that are:**

A. Smaller than the cache size.  
B. Larger than the physical main memory (RAM).  
C. Only read-only.  
D. Located on a remote server.

**Correct Answer:** B  
**Explanation:**  
**Virtual Memory** creates an illusion of a large memory address space by using the hard disk (swap space) as an extension of RAM. This enables running programs whose size exceeds the actual physical RAM installed [web:299].  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q4. Which of the following best describes "Internal Fragmentation" in memory management?**

A. The scattering of free memory blocks across the system.  
B. The wasted space within a fixed-sized block (page) when a process is smaller than the block.  
C. The delay caused by page faults.  
D. The corruption of data due to power failure.

**Correct Answer:** B  
**Explanation:**  
**Internal Fragmentation** occurs in **Paging** systems where memory is allocated in fixed chunks (Pages). If a process needs 5KB but pages are 4KB, it gets two pages (8KB), wasting 3KB *inside* the allocated block. **Segmentation** avoids this but suffers from External Fragmentation [web:299][web:301].  
**Difficulty Level:** Medium

---

**Q5. A cache memory has 128 cache lines. In Direct Mapping, to which line will the main memory block `1000` map?**

A. Line 100  
B. Line 104  
C. Line 120  
D. Line 0

**Correct Answer:** B  
**Explanation:**  
Direct Mapping Formula: $\text{Cache Line} = (\text{Block Address}) \pmod{\text{Number of Cache Lines}}$.
Calculation: $1000 \pmod{128}$.
$1000 = 7 \times 128 + 104$.
Remainder is **104**.  
**Difficulty Level:** Medium

---

**Q6. What is the main advantage of Set-Associative Mapping over Direct Mapping?**

A. It requires less hardware.  
B. It reduces the "Conflict Miss" rate.  
C. It eliminates the need for replacement algorithms.  
D. It increases the access time significantly.

**Correct Answer:** B  
**Explanation:**  
In Direct Mapping, if two active blocks map to the same line, they constantly overwrite each other (Thrashing/Conflict Miss). **Set-Associative** mapping provides a few alternative slots (ways) within a set, significantly reducing these conflicts while being cheaper than Fully Associative [web:294][web:305].  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q7. Statement I: Paging suffers from Internal Fragmentation.**  
**Statement II: Segmentation suffers from External Fragmentation.**

A. Both Statement I and Statement II are true.  
B. Both Statement I and Statement II are false.  
C. Statement I is true, but Statement II is false.  
D. Statement I is false, but Statement II is true.

**Correct Answer:** A  
**Explanation:**  
*   **Paging** allocates fixed-size blocks; the last block is often partially filled (Internal Fragmentation).
*   **Segmentation** allocates variable-sized blocks based on logical units (code, stack). As segments are loaded and removed, free holes of odd sizes appear between them that are too small to use (External Fragmentation) [web:299][web:303].  
**Difficulty Level:** Hard

---

**Q8. Consider a 4-way Set-Associative Cache with a capacity of 16KB and block size of 32 Bytes. How many bits are required for the "Set Index" field if the physical address is 32-bit?**

A. 7 bits  
B. 9 bits  
C. 5 bits  
D. 12 bits

**Correct Answer:** A  
**Explanation:**  
1.  **Number of Lines** = $\frac{\text{Cache Size}}{\text{Block Size}} = \frac{16KB}{32B} = \frac{16384}{32} = 512$ lines.
2.  **Number of Sets** = $\frac{\text{Number of Lines}}{\text{Associativity}} = \frac{512}{4} = 128$ sets.
3.  **Set Index Bits** = $\log_2(128) = 7$ bits.  
**Difficulty Level:** Hard

---

**Q9. Assertion (A): In a virtual memory system, the Translation Lookaside Buffer (TLB) is used to speed up address translation.**  
**Reason (R): The TLB is a small, fast associative cache that stores recent Virtual-to-Physical page mappings, avoiding the need to access the Page Table in main memory.**

A. Both A and R are true, and R is the correct explanation of A.  
B. Both A and R are true, but R is NOT the correct explanation of A.  
C. A is true, but R is false.  
D. A is false, but R is true.

**Correct Answer:** A  
**Explanation:**  
Standard paging requires an extra memory access to read the Page Table before accessing the actual data (doubling access time). The **TLB** caches these translations. If the page is in the TLB (Hit), the translation is instant, restoring performance (R explains A) [web:298].  
**Difficulty Level:** Hard
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 12 MCQs](Chapter_12_Control_Unit.md) | [🏠 Table of Contents](../README.md) | [Next: Chapter 14 MCQs ➡️](Chapter_14_IO_Devices.md)

</div>
