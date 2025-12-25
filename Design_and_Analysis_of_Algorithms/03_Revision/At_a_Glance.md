# At a Glance — Design & Analysis of Algorithms

## Key Paradigms
- Divide & Conquer: solve subproblems; use recursion trees/Master Theorem.
- Greedy: needs greedy-choice + optimal substructure; prove via exchange/cut.
- Dynamic Programming: overlapping subproblems + optimal substructure; memoize/tabulate.
- Backtracking: DFS search with pruning; add feasibility checks early.
- Graph Algorithms: MST (Kruskal/Prim), shortest paths (Dijkstra, Bellman–Ford).

## Must-Know Patterns
- Time classes: O(1), O(log n), O(n), O(n log n), O(n^2), O(2^n), O(n!).
- Asymptotics: prefer Θ when tight; distinguish O/Ω/Θ.
- Proof tools: invariants, exchange, cut, induction.

## Exam Traps
- Greedy without proof → wrong; verify structure before choosing.
- DP without memoization → exponential; identify states and transitions.
- Master Theorem case selection errors; check regularity carefully.
- Stability vs space trade-offs in sorting; pick per constraints.

## Quick Navigation
- 🗺 Flowcharts: [Flowcharts Summary](Flowcharts_Summary.md)
- 📊 Tables: [Tables Summary](Tables_Summary.md)
- 🧾 Quick Notes: [Quick Revision Notes](Quick_Revision_Notes.md)
- 🏠 Home: [README](../README.md)