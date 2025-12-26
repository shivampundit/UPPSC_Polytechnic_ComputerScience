
# Chapter 04: Search Strategies

## Introduction to Search in AI
Search strategies are at the heart of problem-solving in AI. Many AI problems can be formulated as searching for a solution in a state space, where each state represents a possible configuration and actions move the agent from one state to another. Examples include pathfinding, puzzle solving, game playing, and planning.

### State Space Representation
- **State:** A specific configuration of the problem.
- **Initial State:** Where the search begins.
- **Actions:** Possible moves or transitions.
- **Goal Test:** Determines if a state is a solution.
- **Path Cost:** Numeric value representing the cost of a path.

## Uninformed (Blind) Search Strategies
Uninformed search strategies do not use any domain-specific knowledge or heuristics. They treat all nodes equally and explore the state space systematically.

- **Breadth-First Search (BFS):**
	- Explores all nodes at the present depth before moving to the next level.
	- Guarantees the shortest path in unweighted graphs.
	- **Pseudocode:**
		1. Initialize a queue with the initial state.
		2. Loop: Remove the first node, check for goal, expand and enqueue children.
	- **Example:** Finding the shortest path in a maze.

- **Depth-First Search (DFS):**
	- Explores as far as possible along each branch before backtracking.
	- Uses less memory but may get stuck in deep or infinite branches.
	- **Pseudocode:**
		1. Initialize a stack with the initial state.
		2. Loop: Pop the top node, check for goal, expand and push children.
	- **Example:** Solving a maze by always turning left.

- **Uniform Cost Search:**
	- Expands the node with the lowest path cost (uses a priority queue).
	- Useful for weighted graphs where costs differ.
	- **Example:** Finding the cheapest route in a transportation network.

- **Depth-Limited Search:**
	- DFS with a predetermined depth limit to avoid infinite descent.
	- **Example:** Game tree search with a maximum number of moves.

- **Iterative Deepening Search:**
	- Repeatedly applies DFS with increasing depth limits.
	- Combines the space efficiency of DFS with the completeness of BFS.

## Informed (Heuristic) Search Strategies
Informed search strategies use problem-specific knowledge (heuristics) to guide the search, making them more efficient for large or complex problems.

- **Best-First Search:**
	- Selects the most promising node based on a heuristic function h(n).

## Advanced Topics
- **Heuristics:** Admissibility vs consistency; dominance relations; pattern databases.
- **Memory-Bounded Search:** IDA*, SMA* to handle large state spaces.
- **Constraint Satisfaction Problems (CSPs):** Backtracking, arc consistency (AC-3), heuristics (MRV, LCV), local search.
- **Local Search:** Simulated annealing, tabu search; handling large combinatorial landscapes.
- **SAT & Planning:** Reduction to SAT/SMT; heuristic-guided plan synthesis.
	- **Example:** Greedy search for the closest city in a route-planning problem.

- **Greedy Search:**
	- Chooses the node that appears to be closest to the goal (minimizes h(n)).
	- Fast but not always optimal.

- **A* Search:**
	- Combines path cost (g(n)) and heuristic (h(n)): f(n) = g(n) + h(n).
	- Guarantees optimality if the heuristic is admissible (never overestimates).
	- **Pseudocode:**
		1. Initialize a priority queue with the initial state.
		2. Loop: Remove node with lowest f(n), check for goal, expand and enqueue children with updated costs.
	- **Example:** GPS navigation systems.

- **Hill Climbing:**
	- Moves to the neighbor with the highest value (or lowest cost).
	- Can get stuck in local optima or plateaus.
	- **Variants:** Steepest ascent, stochastic, simulated annealing.

- **Beam Search:**
	- Explores a fixed number (beam width) of best nodes at each level.
	- Useful for large search spaces where full expansion is impractical.

## Common Algorithms
- **A* Algorithm:** Widely used for pathfinding and graph traversal in robotics, games, and logistics.
- **IDA* (Iterative Deepening A*):** Combines the space efficiency of DFS with the optimality of A*, suitable for memory-constrained environments.

## Advanced Concepts
- **Admissible Heuristic:** Never overestimates the true cost to reach the goal.
- **Consistent (Monotonic) Heuristic:** For every node n and successor n', h(n) ≤ c(n, n') + h(n').
- **Heuristic Design:** Good heuristics are problem-specific and can dramatically improve search efficiency.
- **Search Complexity:** Time and space complexity depend on branching factor, depth, and heuristic quality.

## Real-World Applications
- **Puzzle Solving:** 8-puzzle, Rubik’s cube (A*, IDA*)
- **Pathfinding:** GPS navigation, robot motion planning (A*, BFS)
- **Game Playing:** Chess, Go (minimax with alpha-beta pruning, heuristic search)
- **Planning:** Automated scheduling, logistics, resource allocation

Search strategies are essential for solving a wide range of AI problems, from simple puzzles to complex real-world tasks, and form the basis for intelligent decision-making in autonomous systems.
