# Chapter 04: Genetic Algorithms

## Objectives
- Understand biological evolution principles and their computational analog
- Master GA terminology: population, chromosome, gene, fitness, etc.
- Learn various encoding schemes and their applications
- Understand fitness function design and scaling techniques
- Master selection methods with mathematical formulations
- Comprehend crossover and mutation operators in detail
- Learn advanced GA techniques and parameter tuning
- Understand schema theorem and building blocks hypothesis
- Apply GAs to optimization problems with worked examples
- Explore variants and hybrid approaches

---

## 1. Introduction to Genetic Algorithms

### 1.1 Biological Evolution Principles

**Natural Selection (Charles Darwin):**
- **Survival of the Fittest**: Individuals better adapted to environment survive longer
- **Reproduction**: Fitter individuals have higher probability of reproduction
- **Heredity**: Offspring inherit characteristics from parents
- **Variation**: Mutations introduce diversity in population
- **Competition**: Limited resources create selection pressure

**Evolution Process:**
1. Population of individuals with varying traits
2. Competition for limited resources
3. Fitter individuals survive and reproduce
4. Offspring inherit parental traits with some variation
5. Over generations, population adapts to environment

**Key Concepts:**
- **Genotype**: Genetic encoding (DNA)
- **Phenotype**: Physical characteristics expressed
- **Gene**: Unit of heredity
- **Allele**: Variant forms of a gene
- **Fitness**: Measure of reproductive success

### 1.2 Genetic Algorithms Overview

**Definition:**
Genetic Algorithms are search and optimization algorithms inspired by natural evolution. They use mechanisms of selection, crossover, and mutation to evolve solutions to problems.

**Key Characteristics:**
- **Population-based**: Works with multiple solutions simultaneously
- **Stochastic**: Uses randomness (not deterministic)
- **Parallel search**: Explores multiple regions of search space
- **Derivative-free**: Doesn't require gradient information
- **Global optimization**: Can escape local optima

**When to Use GAs:**
- Search space is large and complex
- Problem is NP-hard or non-differentiable
- Multiple local optima exist
- Gradient information unavailable
- Parallel evaluation possible

**Advantages:**
- Global optimization capability
- Applicable to diverse problems
- Robust to noise
- Parallelizable
- Flexible (easy to adapt)

**Disadvantages:**
- Computationally expensive (many evaluations)
- No guarantee of optimal solution
- Parameter tuning required
- Premature convergence possible
- Can be slow to fine-tune solutions

---

## 2. GA Terminology

### 2.1 Core Concepts

**Population:**
- Set of candidate solutions (individuals)
- Size typically 50-1000 (problem-dependent)
- Represents current generation

**Individual (Chromosome):**
- Single candidate solution
- Encoded representation of solution
- Evolves over generations

**Gene:**
- Single element of chromosome
- Basic unit of information
- Can be binary bit, integer, real value, etc.

**Allele:**
- Possible value of a gene
- Example: For binary gene, alleles are {0, 1}

**Genotype:**
- Encoded representation (chromosome)
- What GA manipulates

**Phenotype:**
- Decoded solution (actual values)
- What is evaluated for fitness

**Fitness:**
- Quality measure of solution
- Guides selection process
- Higher fitness = better solution

**Generation:**
- One iteration of GA cycle
- Population evolves from one generation to next

### 2.2 Example Illustration

**Problem:** Optimize f(x) = x² where x ∈ [0, 31]

**Binary Encoding (5 bits):**
```
Chromosome: 10110
Genes: [1, 0, 1, 1, 0]
Genotype: "10110"
Phenotype: x = 22 (decimal value)
Fitness: f(22) = 484
```

---

## 3. Encoding Schemes

### 3.1 Binary Encoding

**Representation:**
- String of 0s and 1s
- Most common encoding

**Advantages:**
- Simple
- Theoretical foundation (schema theorem)
- Easy crossover and mutation

**Disadvantages:**
- Hamming cliff problem (large change for small value change)
- Precision limited by string length
- Not intuitive for continuous variables

**Example: Function Optimization**
```
Optimize f(x) = x² where x ∈ [0, 31]
Encoding: 5-bit binary
Chromosome: 11001 → x = 25 → f(25) = 625

Precision = (max - min) / (2^n - 1) = 31/31 = 1
```

**Hamming Cliff Example:**
```
15 = 01111  →  change 1 bit  →  16 = 10000
Small value change requires flipping all bits!
```

### 3.2 Gray Code Encoding

**Purpose:** Solve Hamming cliff problem

**Property:** Adjacent values differ by only 1 bit

**Conversion (Binary ↔ Gray):**
```
Binary to Gray:
  g[0] = b[0]
  g[i] = b[i] XOR b[i-1] for i > 0

Gray to Binary:
  b[0] = g[0]
  b[i] = b[i-1] XOR g[i] for i > 0
```

**Example:**
```
Decimal | Binary | Gray Code
0       | 000    | 000
1       | 001    | 001
2       | 010    | 011
3       | 011    | 010
4       | 100    | 110
5       | 101    | 111
6       | 110    | 101
7       | 111    | 100
```

**Advantages:**
- Smooth transitions between adjacent values
- Better for continuous optimization
- Reduces disruptive crossover effects

### 3.3 Real-Valued Encoding

**Representation:**
- Vector of real numbers
- Direct representation

**Example:**
```
Problem: Optimize f(x₁, x₂) where x₁, x₂ ∈ [-5, 5]
Chromosome: [2.34, -1.78]
```

**Advantages:**
- Natural for continuous variables
- High precision
- No encoding/decoding needed
- More compact

**Disadvantages:**
- Requires specialized operators
- Loss of theoretical foundation

**Use Cases:**
- Function optimization
- Neural network weight optimization
- Parameter tuning

### 3.4 Integer/Permutation Encoding

**Integer Encoding:**
```
Problem: Select k items from n options
Chromosome: [3, 1, 7, 2, 9]
Each gene is an integer from valid range
```

**Permutation Encoding:**
```
Problem: Traveling Salesman Problem (TSP)
Cities: {1, 2, 3, 4, 5}
Chromosome: [2, 4, 1, 5, 3]
Represents tour: Start→2→4→1→5→3→Start
```

**Constraints:**
- All integers must be unique (for permutation)
- Must maintain validity after crossover/mutation

**Special Operators Required:**
- Order crossover (OX)
- Swap mutation
- Inversion mutation

### 3.5 Tree-Based Encoding

**Representation:**
- Hierarchical tree structure
- Used in genetic programming

**Example: Mathematical Expression**
```
Expression: (x + 2) × (y - 1)

Tree:
        ×
       / \
      +   -
     / \ / \
    x  2 y  1

Chromosome: [×, +, x, 2, -, y, 1] (prefix notation)
```

**Applications:**
- Evolving programs
- Symbolic regression
- Artificial intelligence

---

## 4. Fitness Function

### 4.1 Design Principles

**Requirements:**
- **Quantitative**: Returns numerical value
- **Consistent**: Same input → same output
- **Discriminatory**: Distinguishes better from worse solutions
- **Computable**: Feasible to evaluate

**Types:**

**A. Direct Fitness:**
```
Maximize f(x) = x²
Fitness(x) = f(x)
```

**B. Penalty-Based Fitness:**
```
For constrained problems:
Fitness(x) = f(x) - penalty(x)

penalty(x) = Σ max(0, gᵢ(x))  for constraints gᵢ(x) ≤ 0
```

**C. Multi-Objective Fitness:**
```
Multiple objectives: f₁(x), f₂(x), ...
Fitness(x) = w₁f₁(x) + w₂f₂(x) + ...  (weighted sum)
Or: Pareto dominance ranking
```

### 4.2 Fitness Scaling

**Problem:** Raw fitness may not provide adequate selection pressure

**Linear Scaling:**
$$F' = aF + b$$

where a and b chosen such that:
- Average fitness maps to average
- Maximum doesn't dominate too much

**Sigma Scaling:**
$$F' = \max(F - (\bar{F} - c\sigma), 0)$$

where:
- $\bar{F}$ = average fitness
- σ = standard deviation
- c = constant (typically 2)

**Power Law Scaling:**
$$F' = F^k$$

where k > 1 increases selection pressure

**Rank-Based Fitness:**
1. Sort individuals by raw fitness
2. Assign fitness based on rank (not raw value)
3. Linear or exponential ranking

**Example:**
```
Raw fitness: [10, 50, 30, 90, 70]
Rank:        [1,  3,  2,  5,  4]
Rank fitness:[1,  3,  2,  5,  4]  (linear)
```

### 4.3 Constraint Handling

**Methods:**

**A. Penalty Functions:**
```
Fitness(x) = f(x) - M × violation(x)

where M is large penalty coefficient
```

**B. Repair Mechanisms:**
- Modify invalid solutions to make them valid
- Example: For TSP, fix duplicate cities

**C. Death Penalty:**
- Assign zero fitness to invalid solutions
- Simple but can be wasteful

**D. Feasibility-Based Selection:**
- Feasible solutions always preferred over infeasible
- Among feasible, choose by fitness
- Among infeasible, choose by constraint violation

---

## 5. Selection Methods

### 5.1 Roulette Wheel Selection (Fitness Proportionate)

**Concept:** Probability of selection proportional to fitness

**Algorithm:**
```
1. Compute total fitness: F_total = Σ fᵢ
2. Compute selection probability: pᵢ = fᵢ / F_total
3. Generate random r ∈ [0, 1]
4. Select individual i where Σ_{j=1}^{i-1} pⱼ < r ≤ Σ_{j=1}^i pⱼ
```

**Mathematical Formulation:**
$$P(\text{select } i) = \frac{f_i}{\sum_{j=1}^N f_j}$$

**Example:**
```
Fitness: [10, 20, 30, 40]
Total: 100
Probabilities: [0.1, 0.2, 0.3, 0.4]
Cumulative: [0.1, 0.3, 0.6, 1.0]

Random r = 0.45 → Select individual 3 (0.3 < 0.45 ≤ 0.6)
```

**Advantages:**
- Simple to implement
- Selection probability matches fitness

**Disadvantages:**
- Premature convergence if one individual much fitter
- No selection pressure if fitness similar
- Requires non-negative fitness

**Stochastic Universal Sampling (SUS):**
- Improvement over roulette wheel
- Uses multiple evenly-spaced pointers
- Reduces variance, ensures expected selections

### 5.2 Tournament Selection

**Concept:** Select k individuals randomly, choose best among them

**Algorithm:**
```
1. Randomly select k individuals (tournament size)
2. Evaluate fitness of selected individuals
3. Select best individual from tournament
4. Repeat for each parent needed
```

**Tournament Size Effect:**
- k = 2: Low selection pressure (most common)
- k = N: Only best individual selected (too greedy)
- Typical: k ∈ {2, 3, 5}

**Example:**
```
Population fitness: [10, 50, 30, 90, 70]
Tournament size k = 3

Selection 1:
  Random pick: individuals 1, 3, 4 with fitness [10, 30, 90]
  Select: individual 4 (fitness 90)

Selection 2:
  Random pick: individuals 2, 3, 5 with fitness [50, 30, 70]
  Select: individual 5 (fitness 70)
```

**Probabilistic Tournament:**
- Select best with probability p (typically 0.75-0.9)
- Select second-best with probability p(1-p)
- And so on...

**Advantages:**
- No fitness scaling needed
- Adjustable selection pressure (via k)
- Efficient
- Works with negative fitness

**Disadvantages:**
- Can converge too fast if k large

### 5.3 Rank-Based Selection

**Concept:** Selection probability based on rank, not raw fitness

**Algorithm:**
```
1. Sort population by fitness
2. Assign rank: best = N, worst = 1
3. Selection probability proportional to rank
```

**Linear Ranking:**
$$P(i) = \frac{1}{N}\left[2 - s + \frac{2(s-1)(r_i - 1)}{N-1}\right]$$

where:
- N = population size
- $r_i$ = rank of individual i
- s = selection pressure ∈ [1, 2]

**Advantages:**
- Maintains selection pressure
- No premature convergence from super-individuals
- No fitness scaling needed

**Disadvantages:**
- Slower than roulette wheel
- Ignores magnitude of fitness differences

### 5.4 Elitism

**Concept:** Preserve best individuals directly in next generation

**Implementation:**
```
1. Identify top n individuals (typically 1-5% of population)
2. Copy them unchanged to next generation
3. Fill remaining population with offspring
```

**Advantages:**
- Guarantees monotonic improvement (best fitness never decreases)
- Faster convergence
- Prevents loss of good solutions

**Disadvantages:**
- Can reduce diversity
- May lead to premature convergence

**Recommended:** Always use elitism with small elite size (1-5% of population)

---

## 6. Crossover Operators

### 6.1 Single-Point Crossover

**Concept:** Select one crossover point, swap segments

**Algorithm:**
```
1. Randomly select crossover point k ∈ [1, L-1]
2. Offspring1 = Parent1[1:k] + Parent2[k+1:L]
3. Offspring2 = Parent2[1:k] + Parent1[k+1:L]
```

**Example:**
```
Parent1: [1|0 1 1 0 1]  (point = 1)
Parent2: [1|1 0 0 1 0]

Offspring1: [1|1 0 0 1 0]
Offspring2: [1|0 1 1 0 1]
```

**Advantages:**
- Simple to implement
- Preserves building blocks (partially)

**Disadvantages:**
- Position-dependent
- May disrupt important gene combinations

### 6.2 Two-Point Crossover

**Concept:** Select two points, swap middle segment

**Algorithm:**
```
1. Randomly select two points k₁, k₂ where k₁ < k₂
2. Offspring1 = Parent1[1:k₁] + Parent2[k₁+1:k₂] + Parent1[k₂+1:L]
3. Offspring2 = Parent2[1:k₁] + Parent1[k₁+1:k₂] + Parent2[k₂+1:L]
```

**Example:**
```
Parent1: [1 0|1 1 0|1 0]  (points = 2, 5)
Parent2: [1 1|0 0 1|0 1]

Offspring1: [1 0|0 0 1|1 0]
Offspring2: [1 1|1 1 0|0 1]
```

**Advantages:**
- Less position-dependent than single-point
- Can combine distant genes

### 6.3 Uniform Crossover

**Concept:** Each gene independently inherits from either parent

**Algorithm:**
```
1. Generate random mask same length as chromosome
2. For each gene i:
   If mask[i] = 1: Offspring1[i] = Parent1[i], Offspring2[i] = Parent2[i]
   If mask[i] = 0: Offspring1[i] = Parent2[i], Offspring2[i] = Parent1[i]
```

**Example:**
```
Parent1:  [1 0 1 1 0 1 0]
Parent2:  [1 1 0 0 1 0 1]
Mask:     [1 0 1 0 1 0 1]

Offspring1: [1 1 1 0 0 0 0]
Offspring2: [1 0 0 1 1 1 1]
```

**Advantages:**
- Position-independent
- High disruptive power
- Good exploration

**Disadvantages:**
- May destroy building blocks
- High variance

### 6.4 Arithmetic Crossover (Real-Valued)

**Concept:** Linear combination of parents

**Algorithm:**
```
Offspring1 = α × Parent1 + (1-α) × Parent2
Offspring2 = (1-α) × Parent1 + α × Parent2

where α ∈ [0, 1] (typically α = 0.5)
```

**Example:**
```
Parent1: [2.5, 3.7, 1.2]
Parent2: [4.1, 2.3, 5.6]
α = 0.5

Offspring1: [3.3, 3.0, 3.4]
Offspring2: [3.3, 3.0, 3.4]  (same if α = 0.5)
```

**Variants:**
- **Whole Arithmetic**: All genes same α
- **Single Arithmetic**: One gene only
- **Simple Arithmetic**: Some genes from P1, rest averaged

### 6.5 BLX-α Crossover (Blend Crossover)

**Concept:** Offspring in extended range around parents

**Algorithm:**
```
For each gene i:
  I = |Parent1[i] - Parent2[i]|
  min_val = min(Parent1[i], Parent2[i]) - α×I
  max_val = max(Parent1[i], Parent2[i]) + α×I
  Offspring[i] = random(min_val, max_val)

Typical α = 0.5
```

**Example:**
```
Parent1[i] = 2.0, Parent2[i] = 6.0
I = 4.0, α = 0.5
min_val = 2.0 - 0.5×4.0 = 0.0
max_val = 6.0 + 0.5×4.0 = 8.0
Offspring[i] ∈ [0.0, 8.0]
```

**Advantages:**
- Exploration beyond parent range
- Good for continuous optimization

### 6.6 Order Crossover (OX) for Permutations

**Used for:** TSP, scheduling problems

**Algorithm:**
```
1. Select two crossover points
2. Copy segment from Parent1 to Offspring
3. Fill remaining positions with Parent2's elements in order
```

**Example (TSP):**
```
Parent1: [1 2|3 4 5|6 7 8]  (points = 2, 5)
Parent2: [4 5 2 6 8 7 3 1]

Step 1: Copy segment to Offspring1
Offspring1: [_ _|3 4 5|_ _ _]

Step 2: Fill from Parent2 (starting after second point, wrapping)
Parent2 order: 6 8 7 3 1 4 5 2 → remove 3,4,5 → 6 8 7 1 2
Offspring1: [1 2|3 4 5|6 8 7]
```

**Advantages:**
- Preserves relative order
- Maintains validity (no duplicates)

---

## 7. Mutation Operators

### 7.1 Bit-Flip Mutation (Binary)

**Concept:** Flip each bit with small probability

**Algorithm:**
```
For each gene i:
  Generate random r ∈ [0, 1]
  If r < p_mutation:
    flip bit[i]
```

**Mutation Probability:** Typically $p_m = 1/L$ where L = chromosome length

**Example:**
```
Original: [1 0 1 1 0 1 0]
Mutate position 4: [1 0 1 0 0 1 0]
```

**Purpose:**
- Maintain diversity
- Escape local optima
- Fine-tune solutions

### 7.2 Swap Mutation (Permutation)

**Concept:** Exchange two randomly selected genes

**Algorithm:**
```
1. Select two random positions i, j
2. Swap chromosome[i] ↔ chromosome[j]
```

**Example:**
```
Original: [1 2 3 4 5 6 7]
Swap positions 2 and 5: [1 5 3 4 2 6 7]
```

### 7.3 Inversion Mutation (Permutation)

**Concept:** Reverse order of substring

**Algorithm:**
```
1. Select two random positions i, j (i < j)
2. Reverse chromosome[i:j]
```

**Example:**
```
Original: [1 2 3 4 5 6 7]
Invert positions 2-5: [1 5 4 3 2 6 7]
```

### 7.4 Gaussian Mutation (Real-Valued)

**Concept:** Add Gaussian noise

**Algorithm:**
```
chromosome[i] = chromosome[i] + N(0, σ²)

where N(0, σ²) is Gaussian random variable
```

**Adaptive σ:**
```
σ = σ₀ × (1 - generation/max_generation)
```
Decreases over time for fine-tuning

**Example:**
```
Original: [2.5, 3.7, 1.2]
Noise: [0.1, -0.3, 0.2]
Mutated: [2.6, 3.4, 1.4]
```

### 7.5 Polynomial Mutation

**Concept:** Polynomial probability distribution

**Algorithm:**
```
δ = (2u)^(1/(η+1)) - 1  if u < 0.5
δ = 1 - (2(1-u))^(1/(η+1))  if u ≥ 0.5

chromosome[i] = chromosome[i] + δ × (upper_bound - lower_bound)

where u ~ Uniform(0,1), η = distribution index (typically 20)
```

**Properties:**
- Small changes more likely than large
- Bounded by domain limits

### 7.6 Non-Uniform Mutation

**Concept:** Mutation range decreases over generations

**Algorithm:**
```
If random < 0.5:
  chromosome[i] = chromosome[i] + Δ(t, upper_bound - chromosome[i])
Else:
  chromosome[i] = chromosome[i] - Δ(t, chromosome[i] - lower_bound)

where Δ(t, y) = y × (1 - r^((1-t/T)^b))
  t = current generation
  T = max generations
  b = shape parameter
  r ~ Uniform(0,1)
```

**Effect:** Large changes early, fine-tuning later

---

## 8. GA Parameters

### 8.1 Population Size

**Effects:**

**Small Population (20-50):**
- Pros: Fast per generation, low memory
- Cons: Low diversity, premature convergence, may miss optima

**Large Population (200-1000):**
- Pros: High diversity, better exploration, more robust
- Cons: Slow per generation, high memory

**Guidelines:**
- Simple problems: 50-100
- Complex problems: 100-500
- Multi-modal problems: 200-1000

**Rule of Thumb:** N ≈ 10 × chromosome_length

### 8.2 Crossover Rate

**Typical Values:** $p_c ∈ [0.6, 0.95]$

**Effects:**

**High Crossover (0.9):**
- Rapid evolution
- Good exploration
- May disrupt good solutions

**Low Crossover (0.6):**
- More individuals preserved
- Slower convergence
- Less exploration

**Recommended:** Start with 0.8-0.9

### 8.3 Mutation Rate

**Typical Values:** $p_m = 1/L$ (L = chromosome length)

**Effects:**

**High Mutation (0.1):**
- High diversity
- Random search behavior
- Slow convergence

**Low Mutation (0.001):**
- Exploitation-focused
- Risk of stagnation
- Fast convergence

**Recommended:** 
- Binary: $p_m = 1/L$
- Real-valued: $p_m = 1/n$ (n = number of variables)

### 8.4 Selection Pressure

**Definition:** Degree to which better individuals preferred

**Control:**
- Tournament size (larger = higher pressure)
- Elite size (larger = higher pressure)
- Ranking parameter s (larger = higher pressure)

**Trade-off:**
- High pressure: Fast convergence, premature convergence risk
- Low pressure: Slow convergence, better exploration

**Recommended:** Moderate pressure with diversity maintenance

### 8.5 Termination Criteria

**Options:**

**A. Fixed Generations:**
```
Stop after T generations
Simple but may be wasteful or insufficient
```

**B. Fitness Threshold:**
```
Stop when best fitness ≥ target
Requires knowing good fitness value
```

**C. Convergence:**
```
Stop when improvement < ε for k consecutive generations
Adaptive to problem difficulty
```

**D. Diversity:**
```
Stop when population diversity < threshold
Indicates convergence
```

**E. Time Limit:**
```
Stop after specified time
Practical for time-critical applications
```

**Recommended:** Combine multiple criteria (e.g., max generations OR convergence)

---

## 9. Schema Theorem and Building Blocks

### 9.1 Schema (Schemata)

**Definition:** Template describing subset of strings with similarities

**Notation:**
- 0, 1 for fixed positions
- * for "don't care" (wildcard)

**Example:**
```
Schema: 1*0**1
Matches: 100001, 110011, 100101, 110101, etc.
```

**Schema Properties:**

**Order o(H):**
- Number of fixed positions (non-*)
- Example: o(1*0**1) = 3

**Defining Length δ(H):**
- Distance between first and last fixed position
- Example: δ(1*0**1) = 5 - 1 = 4

### 9.2 Schema Theorem (Holland, 1975)

**Statement:**
Short, low-order, above-average schemata receive exponentially increasing trials in successive generations.

**Mathematical Formulation:**

Expected number of schema H instances in next generation:
$$E[m(H, t+1)] \geq m(H, t) \frac{f(H)}{\bar{f}} \left[1 - p_c \frac{\delta(H)}{L-1} - o(H)p_m\right]$$

where:
- m(H, t) = number of instances of H at generation t
- f(H) = average fitness of H
- $\bar{f}$ = population average fitness
- $p_c$ = crossover probability
- $p_m$ = mutation probability
- L = chromosome length

**Interpretation:**
- **Selection term** $\frac{f(H)}{\bar{f}}$: Above-average schemata increase
- **Crossover term** $p_c \frac{\delta(H)}{L-1}$: Short defining length survives better
- **Mutation term** $o(H)p_m$: Low order survives better

**Implications:**
- GAs implicitly process many schemata in parallel
- Good building blocks (short, low-order, fit) propagate exponentially
- Called "implicit parallelism"

### 9.3 Building Blocks Hypothesis

**Concept:**
GAs work by discovering, emphasizing, and recombining good "building blocks" (partial solutions).

**Process:**
1. Early generations: Identify short, fit schemata
2. Middle generations: Combine building blocks
3. Late generations: Fine-tune complete solutions

**Example: Function Optimization**
```
Suppose optimal solution: 1111111111
Building blocks might be:
  111***** (first 3 bits)
  ****111** (middle 3 bits)
  *******111 (last 3 bits)

GA combines these building blocks to form complete solution
```

**Challenges:**
- **Deception**: Misleading building blocks
- **Epistasis**: Gene interactions (non-linearity)
- **Linkage**: Related genes far apart disrupted by crossover

---

## 10. Advanced GA Techniques

### 10.1 Niching and Speciation

**Purpose:** Maintain multiple optima in population

**Fitness Sharing:**
```
Shared fitness: f'(xᵢ) = f(xᵢ) / Σⱼ sh(d(xᵢ, xⱼ))

Sharing function: sh(d) = 1 - (d/σ_share)^α if d < σ_share, else 0

where:
  d(xᵢ, xⱼ) = distance between individuals
  σ_share = niche radius
  α = shape parameter (typically 1)
```

**Effect:** Reduces fitness of crowded regions, encourages diversity

**Crowding:**
- Replace similar individuals in population
- Maintains diverse solutions

### 10.2 Adaptive Operators

**Adaptive Crossover/Mutation Rates:**

**Method 1: Generation-based**
```
p_c(t) = p_c_max - (p_c_max - p_c_min) × t/T
p_m(t) = p_m_max - (p_m_max - p_m_min) × t/T
```

**Method 2: Fitness-based**
```
For fitness f and max fitness f_max:
p_c = k₁(f_max - f)/(f_max - f_avg) if f ≥ f_avg, else k₃
p_m = k₂(f_max - f)/(f_max - f_avg) if f ≥ f_avg, else k₄

Higher rates for below-average individuals
```

**Advantages:**
- Automatic parameter tuning
- Exploration early, exploitation late
- Adapts to population state

### 10.3 Island Model (Parallel GA)

**Concept:** Multiple subpopulations evolve independently with periodic migration

**Structure:**
```
Island 1 ←→ Island 2
   ↕           ↕
Island 3 ←→ Island 4
```

**Parameters:**
- **Migration rate**: How many individuals migrate
- **Migration interval**: How often migration occurs
- **Topology**: How islands connected (ring, grid, fully connected)

**Advantages:**
- Exploits parallel hardware
- Maintains diversity (different islands explore different regions)
- Reduces premature convergence
- Can use different operators per island

**Migration Strategies:**
- Send best individuals
- Random selection
- Send worst to be replaced

---

## 11. GA Variants

### 11.1 Steady-State GA

**Difference from Generational GA:**
- Replace only few individuals per iteration
- Not entire population

**Algorithm:**
```
Initialize population
While not terminated:
    Select parents
    Apply crossover and mutation
    Evaluate offspring
    Replace worst individuals in population with offspring
```

**Advantages:**
- Smoother convergence
- Better for online optimization
- More efficient (evaluates fewer individuals)

**Disadvantages:**
- Can converge faster (less diversity)

### 11.2 Micro-GA

**Concept:** Very small population (5-10), frequent restarts

**Algorithm:**
```
Initialize small population
While not terminated:
    Run GA until convergence (low diversity)
    Keep best individual
    Reinitialize population (keeping best)
```

**Advantages:**
- Fast convergence per cycle
- Good for limited evaluations
- Memory efficient

**Use Cases:**
- Expensive fitness evaluations
- Embedded systems

### 11.3 Messy GA

**Features:**
- Variable-length chromosomes
- Genes have position tags
- Explicit building block manipulation

**Purpose:** Better handle building block assembly

### 11.4 CHC (Cross-generational elitist selection, Heterogeneous recombination, Cataclysmic mutation)

**Features:**
- No traditional mutation
- Only crossover distinct parents
- Elitist selection
- Restart when diversity low

**Advantages:**
- Fast convergence
- Maintains diversity longer

---

## 12. Convergence Analysis

### 12.1 Premature Convergence

**Definition:** Population converges to local optimum, loses diversity

**Causes:**
- Too high selection pressure
- Small population
- Low mutation rate
- Lack of diversity maintenance

**Symptoms:**
- All individuals very similar
- Fitness stops improving
- Operators have little effect

**Solutions:**
- Increase mutation rate
- Use fitness sharing
- Increase population size
- Use island model
- Adaptive operators
- Restart strategies

### 12.2 Diversity Measures

**Genotypic Diversity:**
```
D_genotype = (1/N²) Σᵢ Σⱼ d(xᵢ, xⱼ)

where d(xᵢ, xⱼ) = Hamming distance or Euclidean distance
```

**Phenotypic Diversity:**
```
D_phenotype = σ(fitness) / μ(fitness)

Coefficient of variation of fitness values
```

**Monitoring:**
- Plot diversity over generations
- Alert if diversity drops below threshold
- Trigger diversity injection mechanisms

### 12.3 Convergence Speed

**Factors Affecting Speed:**
- Population size (larger = slower per generation)
- Selection pressure (higher = faster convergence)
- Crossover rate (higher = faster exploration)
- Mutation rate (lower = faster convergence)
- Problem difficulty (more optima = slower)

**Trade-off:**
Fast convergence vs. Quality of solution

---

## 13. Applications of GAs

### 13.1 Traveling Salesman Problem (TSP)

**Problem:** Find shortest tour visiting all cities exactly once

**Encoding:** Permutation of city IDs
```
Cities: {1, 2, 3, 4, 5}
Chromosome: [2, 4, 1, 5, 3]
Tour: Start → 2 → 4 → 1 → 5 → 3 → Start
```

**Fitness:**
```
Fitness = 1 / (total_distance + ε)
or
Fitness = -total_distance
```

**Operators:**
- Selection: Tournament or rank-based
- Crossover: Order crossover (OX) or PMX
- Mutation: Swap or inversion

**Parameters:**
- Population: 100-500
- Crossover rate: 0.8
- Mutation rate: 0.1

### 13.2 Knapsack Problem

**Problem:** Select items to maximize value without exceeding weight capacity

**0/1 Knapsack Encoding:** Binary (1 = item included, 0 = not)
```
Items: {A, B, C, D, E}
Chromosome: [1, 0, 1, 1, 0]
Selected: {A, C, D}
```

**Fitness:**
```
If total_weight ≤ capacity:
    Fitness = total_value
Else:
    Fitness = total_value - penalty × (total_weight - capacity)
```

**Repair Strategy:**
```
If total_weight > capacity:
    Remove items (lowest value/weight ratio first) until feasible
```

### 13.3 Function Optimization

**Problem:** Optimize f(x₁, x₂, ..., xₙ)

**Example: Rastrigin Function (multi-modal)**
$$f(x) = 10n + \sum_{i=1}^n (x_i^2 - 10\cos(2\pi x_i))$$

**Encoding:** Real-valued vector

**Fitness:** 
```
Minimize f(x) → Fitness = -f(x) or 1/(1 + f(x))
```

**Operators:**
- Crossover: BLX-α or arithmetic
- Mutation: Gaussian or polynomial

### 13.4 Neural Network Training

**Problem:** Optimize network weights

**Encoding:** Real-valued vector of all weights and biases

**Fitness:** Negative of loss function (MSE, cross-entropy)

**Challenges:**
- High-dimensional search space
- Many local optima

**Hybrid Approach:**
- GA for architecture search
- Backpropagation for weight fine-tuning

### 13.5 Feature Selection

**Problem:** Select optimal subset of features for machine learning

**Encoding:** Binary (1 = feature selected, 0 = not)
```
Features: {F1, F2, F3, F4, F5}
Chromosome: [1, 0, 1, 0, 1]
Selected: {F1, F3, F5}
```

**Fitness:**
```
Fitness = α × Accuracy - β × (Num_features / Total_features)

where α, β are weights balancing accuracy and feature count
```

### 13.6 Scheduling and Timetabling

**Problem:** Schedule tasks/classes optimally

**Encoding:** Permutation or integer

**Constraints:**
- No conflicts (same resource, same time)
- Room capacities
- Preferences

**Fitness:** Penalty-based on constraint violations and preference satisfaction

---

## 14. Hybrid Approaches

### 14.1 Memetic Algorithms (GA + Local Search)

**Concept:** Combine GA with local search

**Algorithm:**
```
Initialize population
While not terminated:
    GA operators (selection, crossover, mutation)
    For each offspring:
        Apply local search (hill climbing, gradient descent)
    Evaluate and replace
```

**Local Search Methods:**
- Hill climbing
- Simulated annealing
- Gradient descent (for continuous)

**Advantages:**
- GA for global exploration
- Local search for exploitation/fine-tuning
- Often superior to pure GA or pure local search

**Example: TSP**
- GA explores different tour structures
- 2-opt or 3-opt local search refines tours

**Parameters:**
- Local search probability: 0.1-1.0
- Local search iterations: 10-100

### 14.2 Lamarckian vs. Baldwinian Learning

**Lamarckian:**
- Improved solutions replace original in population
- "Learned" traits inherited
- Faster convergence

**Baldwinian:**
- Improved fitness used, but original genotype kept
- Guides search without changing genotype
- Maintains diversity better

### 14.3 GA with Other Metaheuristics

**GA + Simulated Annealing:**
- GA for population-based search
- SA for accepting worse solutions (escape local optima)

**GA + Tabu Search:**
- GA for global search
- Tabu search for intelligent local search

**GA + Particle Swarm Optimization:**
- GA for diversity
- PSO for faster convergence

---

## 15. Worked Example: Function Optimization

**Problem:** Maximize f(x) = x² where x ∈ [0, 31]

**GA Setup:**
- **Encoding:** 5-bit binary
- **Population size:** 4
- **Selection:** Roulette wheel
- **Crossover:** Single-point, $p_c = 0.7$
- **Mutation:** Bit-flip, $p_m = 0.1$
- **Elitism:** Keep best

**Step 1: Initial Population**
```
Individual | Chromosome | x | f(x)
1          | 01101      | 13 | 169
2          | 11000      | 24 | 576
3          | 01000      | 8  | 64
4          | 10011      | 19 | 361

Total fitness = 1170
Average fitness = 292.5
Best = 576 (individual 2)
```

**Step 2: Selection (Roulette Wheel)**
```
Selection probabilities:
P(1) = 169/1170 = 0.144
P(2) = 576/1170 = 0.492
P(3) = 64/1170 = 0.055
P(4) = 361/1170 = 0.309

Cumulative: [0.144, 0.636, 0.691, 1.000]

Random selections:
r₁ = 0.45 → Individual 2 (11000)
r₂ = 0.75 → Individual 4 (10011)
r₃ = 0.20 → Individual 2 (11000)
r₄ = 0.90 → Individual 4 (10011)

Selected (2 pairs):
Pair 1: (11000, 10011)
Pair 2: (11000, 10011)
```

**Step 3: Crossover**
```
Pair 1: (11000, 10011)
Random for crossover: 0.65 < 0.7 → Apply crossover
Crossover point: 3

Parent 1: 110|00
Parent 2: 100|11

Offspring 1: 110|11 = 27, f(27) = 729
Offspring 2: 100|00 = 16, f(16) = 256

Pair 2: (11000, 10011)
Random: 0.85 > 0.7 → No crossover
Offspring 3: 11000 = 24, f(24) = 576
Offspring 4: 10011 = 19, f(19) = 361
```

**Step 4: Mutation**
```
Offspring 1: 11011
For each bit, random < 0.1?
Bit 3: 0.08 < 0.1 → Flip
Result: 11111 = 31, f(31) = 961

Offspring 2: 10000 (no mutations)
f(16) = 256

Offspring 3: 11000 (no mutations)
f(24) = 576

Offspring 4: 10011 (no mutations)
f(19) = 361
```

**Step 5: Elitism**
```
Best from previous generation: 11000, f(24) = 576
Best from offspring: 11111, f(31) = 961
Keep best overall: 11111
```

**Generation 1 Result:**
```
Individual | Chromosome | x  | f(x)
1          | 11111      | 31 | 961 (BEST)
2          | 11000      | 24 | 576
3          | 10000      | 16 | 256
4          | 10011      | 19 | 361

Average fitness = 538.5 (was 292.5) ✓
Best fitness = 961 (was 576) ✓
Found optimal solution!
```

**Observations:**
- Best fitness improved from 576 to 961 in one generation
- Optimal solution (x = 31) found
- Average fitness nearly doubled
- Elitism preserved good solution
- Crossover combined good building blocks (11xxx from parent 1, xxx11 from parent 2)

---

## Key Terms
- **Chromosome**: Encoded solution (genotype)
- **Gene**: Single element of chromosome
- **Allele**: Possible value of gene
- **Fitness**: Quality measure of solution
- **Population**: Set of candidate solutions
- **Generation**: One iteration of GA cycle
- **Selection**: Process of choosing parents
- **Crossover**: Recombination of parent genetic material
- **Mutation**: Random alteration of genes
- **Elitism**: Preserving best individuals
- **Schema**: Template matching subset of chromosomes
- **Building Block**: Short, fit, low-order schema
- **Exploration**: Searching new regions of space
- **Exploitation**: Refining known good solutions
- **Premature Convergence**: Early loss of diversity

---

## Quick Revision

### Core Concepts
1. **GA is inspired by natural evolution**: Selection, crossover, mutation
2. **Encoding matters**: Binary, real-valued, permutation - choose based on problem
3. **Fitness function**: Quantifies solution quality, guides search
4. **Selection**: Tournament (most common), roulette wheel, rank-based
5. **Crossover**: Main search operator, recombines genetic material
6. **Mutation**: Maintains diversity, prevents premature convergence
7. **Elitism**: Always use to preserve best solutions
8. **Parameters**: Balance exploration/exploitation, tune to problem

### Key Formulas
- Selection probability (roulette): $P(i) = f_i / \sum f_j$
- Schema theorem: $E[m(H, t+1)] \geq m(H, t) \frac{f(H)}{\bar{f}} [1 - p_c \frac{\delta(H)}{L-1} - o(H)p_m]$
- Mutation rate: $p_m = 1/L$ (typical)
- Crossover rate: $p_c \in [0.7, 0.9]$ (typical)

### Algorithm
```
1. Initialize population randomly
2. Evaluate fitness
3. While not terminated:
   a. Select parents
   b. Apply crossover
   c. Apply mutation
   d. Evaluate offspring
   e. Replace population (with elitism)
4. Return best individual
```

---

## Exam Tips
1. **Know encodings**: Be able to choose and justify encoding for given problem
2. **Crossover for problem type**: OX for permutations, BLX-α for real-valued
3. **Parameter values**: Know typical ranges and their effects
4. **Schema theorem**: Understand intuition, not just formula
5. **Worked examples**: Practice TSP, knapsack, function optimization
6. **Premature convergence**: Know causes and solutions
7. **Hybrid methods**: Understand why combining GA with local search helps
8. **Compare with other methods**: When GA is better/worse than gradient descent, random search

---

## Practice Questions

1. **Design a GA** for maximizing f(x,y) = x²+ y² where x,y ∈ [-10, 10]. Specify encoding, operators, and parameters.

2. **Apply single-point crossover** to [1, 0, 1, 1, 0] and [1, 1, 0, 0, 1] at position 3. Show offspring.

3. **Calculate selection probabilities** for roulette wheel selection given fitness [10, 30, 20, 40].

4. **Explain why perceptron fails on XOR** and how GA can optimize a 2-layer network to solve it.

5. **Prove schema theorem** informally: why do short, fit schemata propagate?

6. **Design TSP crossover** that maintains tour validity. Show example.

7. **Compare tournament vs. roulette wheel selection**. When is each preferred?

8. **Adaptive mutation**: Design a scheme where $p_m$ decreases over generations. Justify.

9. **Solve knapsack** with 4 items using GA. Show one generation with selection, crossover, mutation.

10. **Hybrid GA**: Propose GA+local search for function optimization. Specify local search method and integration.
