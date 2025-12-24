# Tricks, Tips and Common Mistakes - Design and Analysis of Algorithms

## 🎯 Time Complexity Analysis Tips

### Tricks:
1. **Drop constants:** 5n² → O(n²), not O(5n²)
2. **Drop lower terms:** n² + n → O(n²)
3. **Logarithm base doesn't matter:** O(log₂ n) = O(log₁₀ n)
4. **Multiply nested loops:** O(n) × O(n) = O(n²)

### Common Mistakes:
- ❌ Forgetting loop dependency: for(i) for(j=i) is O(n²), not O(n³)
- ❌ Adding when should multiply: nested is multiply, sequential is add
- ❌ Ignoring best case exists: always mention best/average/worst

## 🔄 Recurrence Relations

### Master Theorem Tricks:
- Draw recursion tree to understand better
- Remember three cases based on f(n) vs n^(log_b a)
- Check regularity condition for Case 3

### Common Mistakes:
- ❌ Using Master Theorem when doesn't apply (e.g., T(n) = 2T(n-1) + 1)
- ❌ Forgetting to check regularity in Case 3
- ❌ Wrong calculation of log_b a

## 🌲 Tree Algorithm Tips

### Red-Black Trees:
- Remember: Red node = 2 black children
- Height ≤ 2log(n+1)
- Rotations are O(1) operations

### Common Mistakes:
- ❌ Forgetting to recolor after operations
- ❌ Not maintaining black-height property

## 📊 Graph Algorithms

### Dijkstra vs Bellman-Ford:
- Dijkstra: Faster O(E log V), but no negative weights
- Bellman-Ford: Slower O(VE), handles negative weights

### Common Mistakes:
- ❌ Using Dijkstra with negative weights
- ❌ Forgetting to initialize distances to ∞
- ❌ Not checking for negative cycles in Bellman-Ford

## 💡 Greedy vs DP

### When to use Greedy:
- Greedy choice property holds
- Examples: Activity selection, Huffman coding, MST

### When to use DP:
- Overlapping subproblems
- Optimal substructure
- Examples: 0/1 Knapsack, LCS, Edit distance

### Common Mistakes:
- ❌ Using greedy for 0/1 Knapsack (need DP!)
- ❌ Using DP when greedy works (inefficient)
- ❌ Not proving greedy correctness

## 🔍 Backtracking Tips

### Optimization:
- Prune early and often
- Order choices by likelihood of success
- Use bounding functions

### Common Mistakes:
- ❌ Not backtracking (forgetting to undo changes)
- ❌ Checking validity too late
- ❌ Missing base cases

## 📝 Exam Tips

### Must Know:
1. Time complexities of all major algorithms
2. Master Theorem (all three cases)
3. Difference between Greedy and DP
4. Graph algorithm applications
5. NP-Completeness basics

### Quick Checks:
- Always mention best/average/worst case
- Show your work (recurrence solving steps)
- Draw diagrams for graph problems
- Verify answer makes sense

### Common Exam Mistakes:
- ❌ Not reading question carefully
- ❌ Rushing through complexity analysis
- ❌ Forgetting to prove greedy correctness
- ❌ Missing space complexity analysis

---

**Learn from mistakes, practice consistently!**
