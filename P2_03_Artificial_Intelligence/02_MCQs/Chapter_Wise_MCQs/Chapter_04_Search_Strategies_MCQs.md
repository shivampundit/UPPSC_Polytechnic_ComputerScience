# Chapter 04: Search Strategies - MCQs

1. Which search strategy guarantees the shortest path in an unweighted graph?
	a) Depth-First Search
	b) Breadth-First Search
	c) Greedy Search
	d) Hill Climbing
   
	**Answer:** b) Breadth-First Search
	**Explanation:** BFS explores all nodes at the current depth before moving deeper, ensuring the shortest path in unweighted graphs. It uses a queue and is both complete and optimal for unweighted graphs.

2. A* search algorithm uses which of the following functions?
	a) Only heuristic function h(n)
	b) Only path cost g(n)
	c) f(n) = g(n) + h(n)
	d) f(n) = g(n) - h(n)
   
	**Answer:** c) f(n) = g(n) + h(n)
	**Explanation:** A* combines the path cost from the start node (g(n)) and the heuristic estimate to the goal (h(n)). If the heuristic is admissible, A* is both complete and optimal.

3. Which search strategy may get stuck in local optima?
	a) Uniform Cost Search
	b) Hill Climbing
	c) Breadth-First Search
	d) Depth-First Search
   
	**Answer:** b) Hill Climbing
	**Explanation:** Hill climbing can get stuck in local optima because it only considers immediate neighbors and does not backtrack. Variants like simulated annealing help overcome this limitation.

4. Which of the following is an uninformed search strategy?
	a) A* Search
	b) Greedy Search
	c) Depth-First Search
	d) Best-First Search
   
	**Answer:** c) Depth-First Search
	**Explanation:** DFS does not use any domain-specific knowledge or heuristics, making it an uninformed (blind) search strategy. It explores as deep as possible before backtracking.

5. In which search strategy is the search space explored level by level?
	a) Depth-First Search
	b) Breadth-First Search
	c) Hill Climbing
	d) Beam Search
   
	**Answer:** b) Breadth-First Search
	**Explanation:** BFS explores all nodes at one level before moving to the next, ensuring that the shallowest solution is found first.

6. Which search strategy is guaranteed to find a solution if one exists, but may not be optimal?
	a) Depth-First Search
	b) Uniform Cost Search
	c) A* Search
	d) Breadth-First Search
   
	**Answer:** a) Depth-First Search
	**Explanation:** DFS is complete for finite search spaces but not optimal. It may find a solution, but not necessarily the shortest or least costly one.

7. What is the main advantage of informed search strategies over uninformed ones?
	a) They use less memory
	b) They use heuristics to guide the search, making it more efficient
	c) They always find the optimal solution
	d) They do not require a goal test
   
	**Answer:** b) They use heuristics to guide the search, making it more efficient
	**Explanation:** Informed search strategies use problem-specific knowledge (heuristics) to prioritize which nodes to explore, often reducing the number of nodes expanded.

8. In A* search, what property must the heuristic function have to guarantee optimality?
	a) It must be random
	b) It must be admissible (never overestimate the true cost)
	c) It must be negative
	d) It must be constant
   
	**Answer:** b) It must be admissible (never overestimate the true cost)
	**Explanation:** An admissible heuristic ensures that A* search will find the optimal solution by never overestimating the cost to reach the goal.

9. Consistent heuristic means:
	a) h(n) ≤ h(n′) + cost(n,n′) for all neighbors
	b) h(n) ≥ true cost
	c) h(n) = 0 always
	d) h(n) is random
   
	**Answer:** a) h(n) ≤ h(n′) + cost(n,n′) for all neighbors
	**Explanation:** Consistency (monotonicity) ensures nondecreasing f-values along paths.

10. Uniform Cost Search is equivalent to:
	a) BFS on weighted graphs with nonnegative costs
	b) DFS
	c) Greedy search
	d) Hill climbing
   
	**Answer:** a) BFS on weighted graphs with nonnegative costs
	**Explanation:** UCS expands nodes in order of path cost; like BFS with weights.

11. Iterative Deepening Search combines:
	a) DFS space efficiency and BFS completeness/optimality on uniform costs
	b) UCS and Greedy
	c) A* and Hill climbing
	d) Beam and BFS only
   
	**Answer:** a) DFS space efficiency and BFS completeness/optimality on uniform costs
	**Explanation:** IDS runs DFS with increasing depth limits, retaining low memory usage.

12. Beam search keeps:
	a) All frontier nodes
	b) A fixed-size set of best candidates at each level
	c) Only one node
	d) Random nodes
   
	**Answer:** b) A fixed-size set of best candidates at each level
	**Explanation:** Beam prunes search aggressively based on heuristic scores.

13. Heuristics derived from relaxed problems are:
	a) Often admissible
	b) Always negative
	c) Always perfect
	d) Rarely useful
   
	**Answer:** a) Often admissible
	**Explanation:** Relaxing constraints yields lower-bound costs.

14. Greedy Best-First Search selects nodes based on:
	a) Lowest path cost g(n)
	b) Lowest heuristic h(n) only
	c) f(n)=g+h
	d) Random choice
   
	**Answer:** b) Lowest heuristic h(n) only
	**Explanation:** Greedy prioritizes proximity to goal; not necessarily optimal.

15. In hill climbing, stochastic variants:
	a) Randomly select among uphill moves to escape local optima
	b) Always choose the best move deterministically
	c) Use full backtracking
	d) Guarantee global optimum
   
	**Answer:** a) Randomly select among uphill moves to escape local optima
	**Explanation:** Stochastic choices reduce getting stuck.

16. Admissibility ensures:
	a) Heuristic never underestimates
	b) Heuristic never overestimates the true cost to goal
	c) Heuristic is zero
	d) Optimality of any algorithm
   
	**Answer:** b) Heuristic never overestimates the true cost to goal
	**Explanation:** A* optimality requires admissible heuristics.

17. Bidirectional search can reduce work by:
	a) Searching from start and goal simultaneously until frontiers meet
	b) Only searching from the start
	c) Using DFS only
	d) No heuristic use
   
	**Answer:** a) Searching from start and goal simultaneously until frontiers meet
	**Explanation:** When applicable, it reduces branching drastically.

18. Dominating heuristic means:
	a) h1(n) ≥ h2(n) for all n and both admissible; h1 expands fewer nodes
	b) h1(n) ≤ h2(n)
	c) Heuristic is random
	d) Heuristic is zero
   
	**Answer:** a) h1(n) ≥ h2(n) for all n and both admissible; h1 expands fewer nodes
	**Explanation:** More informed heuristics dominate others.

19. Memory-bounded A* variants include:
	a) IDA* and SMA*
	b) BFS only
	c) DFS only
	d) Hill climbing
   
	**Answer:** a) IDA* and SMA*
	**Explanation:** They trade memory for performance while retaining optimality properties.

20. The branching factor affects:
	a) The number of nodes expanded exponentially with depth
	b) Only constant time operations
	c) No impact
	d) File sizes
   
	**Answer:** a) The number of nodes expanded exponentially with depth
	**Explanation:** High branching factors dramatically increase search effort.
