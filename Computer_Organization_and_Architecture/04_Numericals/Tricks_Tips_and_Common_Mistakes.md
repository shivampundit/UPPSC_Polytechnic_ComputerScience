# Tricks, Tips & Common Exam Mistakes
## 📚 Navigation

<div align="center">

[⬅️ Previous: Solved Numerical Problems](Solved_Numerical_Problems.md) | [🏠 Table of Contents](../README.md) | Next: *None* ➡️
</div>

## 💡 Shortcuts & Tricks

1.  **Powers of 2 Table (Memorize This!)**
    *   $2^{10} = 1 \text{ K} (1024)$
    *   $2^{20} = 1 \text{ M}$
    *   $2^{30} = 1 \text{ G}$
    *   **Trick:** To find address bits for 4 GB:
        $4 \text{ G} = 2^2 \times 2^{30} = 2^{32} \implies 32 \text{ bits}$.

2.  **Modulo Arithmetic for Cache**
    *   For Direct Mapping Line Index:
        Instead of dividing, just take the **Last N bits** of the block address (where $N = \text{Line Bits}$).
    *   *Example:* Line bits = 5. Address `...10110101`. Index = `10101` (binary) = 21.

3.  **AMAT Approximation**
    *   If Miss Penalty is very large, $AMAT \approx (1-H) \times \text{Miss Penalty}$.
    *   Use this to quickly check if an answer makes sense (it should be slightly higher than Cache Hit time).

4.  **Baud Rate vs Bit Rate**
    *   If the question doesn't specify "multilevel" signaling, assume **Bit Rate = Baud Rate**.

## ⚠️ Common Mistakes & Traps

1.  **Bits vs. Bytes vs. Words**
    *   *Trap:* Question gives memory size in **Bytes** but asks for address lines for a **Word-addressable** memory.
    *   *Fix:* Convert Total Capacity to Words first.
        (e.g., 64 KB memory, 16-bit word $\implies$ $32 \text{ K Words} \implies 15 \text{ address bits}$, NOT 16).

2.  **KB vs Kb**
    *   $B = \text{Byte}$, $b = \text{bit}$.
    *   Transfer rates (Network/Serial) are usually in **bits** (Kbps).
    *   Storage capacities are in **Bytes** (KB).
    *   *Factor of 8 error* is very common here!

3.  **Instruction Length in PC Relative**
    *   *Trap:* Forgetting to update PC *before* adding the offset.
    *   *Rule:* $PC_{new} = PC_{current} + \text{Inst\_Length}$. Then add offset.
    *   Often the problem gives the address of the *current* instruction. You MUST add the length first.

4.  **Capacity Calculation**
    *   When calculating chips, check if the expansion is horizontal (Data bus), vertical (Address space), or both.
    *   *Check:* Total Capacity = Rows $\times$ Columns $\times$ Chip Capacity.

5.  **Tag Bits Calculation**
    *   *Mistake:* Subtracting Offset bits from Cache Size instead of Address Width.
    *   *Rule:* Tag is part of the *Physical Address*, not the Cache Size.
    *   Tag = Phys Addr - (Set/Line Index + Block Offset).

## 🎓 Exam Strategy

*   **Step 0:** Write down `Given:` and convert all units to powers of 2 (e.g., 64K $\to$ $2^{16}$).
*   **Step 1:** Draw a block diagram for mapping problems (Address | Tag | Set | Offset).
*   **Step 2:** Check for "Word Addressable" vs "Byte Addressable".
*   **Step 3:** For performance questions (Speedup, AMAT), check if the answer unit is required in ns, $\mu$s, or cycles.
---

 
