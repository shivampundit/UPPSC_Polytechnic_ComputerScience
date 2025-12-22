# Chapter 13: Memory Organization

## 1. Chapter Objective
To explain the memory hierarchy, focusing on Cache Memory principles and Mapping Techniques (Direct, Associative, Set-Associative).

## 2. Syllabus Coverage
*   **Topic:** Memory.
*   **Module:** 03 (CPU Internal Units).

## 3. Conceptual Introduction
Ideally, we want memory that is **infinitely large**, **instantly fast**, and **free**. Physically, this is impossible.
*   **Solution:** Memory Hierarchy. Use a small amount of fast memory (Cache) near the CPU and a large amount of slow memory (RAM/Disk) further away.
*   **Locality of Reference:** Programs tend to access the same data repeatedly (Temporal) or data nearby (Spatial). Cache exploits this [web:75].

## 4. Core Theory Explanation

### A. Cache Mapping Techniques
How do we find a data block in the Cache?

#### 1. Direct Mapping
*   **Rule:** A block from main memory can go to **only one** specific line in the cache.
*   **Formula:** $Cache Line = (Block Address) \pmod {Number of Cache Lines}$.
*   **Pros:** Simple, fast lookup.
*   **Cons:** High conflict misses (if two active blocks map to the same line, they keep kicking each other out) [web:66][web:69].

#### 2. Associative Mapping (Fully Associative)
*   **Rule:** A block can go to **any** line in the cache.
*   **Hardware:** Requires searching all tags simultaneously (Content Addressable Memory).
*   **Pros:** Lowest miss rate (flexible).
*   **Cons:** Expensive and slower hardware search [web:69][web:78].

#### 3. Set-Associative Mapping
*   **Rule:** A compromise. Cache is divided into "Sets". A block maps to a specific **Set**, but can go into **any Line** within that set (e.g., 2-way or 4-way).
*   **Formula:** $Set Index = (Block Address) \pmod {Number of Sets}$.
*   **Pros:** Good balance of speed and flexibility. Most modern CPUs use this [web:66][web:78].

## 5. Definitions & Key Terminology
| Term | Definition |
| :--- | :--- |
| **Cache Hit** | Data is found in the cache (Fast). |
| **Cache Miss** | Data is not found; must fetch from RAM (Slow). |
| **Tag** | The high-order address bits stored in cache to identify the data block. |
| **Locality of Reference** | The tendency of a processor to access the same set of memory locations repetitively. |

## 6. Visual Learning

**DIAGRAM DESCRIPTION: Direct Mapping Address Structure**
*   **Address Bits:** Divided into three fields.
*   **[ Tag ] [ Line/Index ] [ Word/Offset ]**
    *   **Word:** Selects the specific byte in the block.
    *   **Line:** Selects the slot in the cache.
    *   **Tag:** Stored in the cache to verify identity.

**TABLE: Mapping Comparison**
| Feature | Direct | Associative | Set-Associative |
| :--- | :--- | :--- | :--- |
| **Lookup Logic** | Simple (1 comparator) | Complex (N comparators) | Moderate (K comparators) |
| **Flexibility** | Low (Fixed slot) | High (Any slot) | Medium (Any slot in Set) |
| **Cost** | Low | High | Medium |
| **Hit Ratio** | Lowest | Highest | High |

## 7. Working / Operation
**Example: Direct Mapping**
*   **Cache Size:** 4 blocks (Lines 0-3).
*   **Access:** Block 6.
*   **Map:** $6 \pmod 4 = 2$.
*   **Action:** CPU checks Line 2.
    *   If Tag matches $\rightarrow$ Hit.
    *   If Tag mismatch $\rightarrow$ Miss. Fetch Block 6 from RAM, put in Line 2, update Tag.

## 8. Examples
*   **Library Analogy:**
    *   **Direct:** A book must be on specific Shelf X.
    *   **Associative:** A book can be on any shelf (takes time to find).
    *   **Set-Associative:** A book must be in Section Y (History), but on any shelf within Section Y.

## 9. Lecturer Notes
*   **Key Insight:** Explain that Set-Associative is the "Goldilocks" solution—it solves the conflict problem of Direct Mapping without the extreme cost of Associative Mapping.
*   **Math:** Practice calculating bits. "If Cache=64KB, Block=16B, how many bits for Offset?" (Offset = $\log_2(16) = 4$ bits).

## 10. Exam-Oriented Highlights
*   **Q:** What is the formula for Direct Mapping? **A:** $k = i \pmod N$.
*   **Q:** Which mapping requires the most expensive hardware? **A:** Associative Mapping (requires parallel comparators).
*   **Q:** What principle makes Cache effective? **A:** Locality of Reference (Spatial and Temporal).

## 11. Summary
Memory is organized in a hierarchy to optimize speed and cost. **Cache Memory** bridges the gap between CPU and RAM. **Set-Associative Mapping** is the standard industry approach, offering an optimal trade-off between hardware complexity and hit rate.
