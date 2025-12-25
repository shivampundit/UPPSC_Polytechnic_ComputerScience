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
