# Chapter 04: Genetic Algorithms

## Objectives
- Describe GA representation, fitness, and evolutionary operators.
- Apply selection, crossover, mutation, and elitism to optimize functions.
- Discuss parameter tuning and convergence considerations.

## Theory

### Representation & Fitness
- Chromosome: encoded solution (binary, integer, real-valued); gene: component of chromosome.
- Fitness function evaluates solution quality; normalization/scaling may be used.

### Operators
- Selection: roulette-wheel (fitness-proportional), tournament (pick best among random subset), rank-based.
- Crossover: single-point, two-point, uniform; recombines parental genes.
- Mutation: bit-flip (binary), Gaussian perturbation (real-coded); maintains diversity.
- Elitism: preserve best individuals across generations.

### Parameters & Convergence
- Population size, crossover/mutation rates, selection pressure; balance exploration vs exploitation.
- Premature convergence risks; diversity mechanisms (mutation rate, niche methods).

### Applications & Hybrid Systems
- Optimization of neural network weights/architectures; feature selection; scheduling; routing.
- Hybrid GA with local search (memetic algorithms) improves fine-tuning.

## Key Terms
- Chromosome, Fitness, Selection, Crossover, Mutation, Elitism, Exploration/Exploitation.

## Quick Revision
- Tournament selection offers stable selection pressure.
- Elitism prevents loss of best solutions; mutation preserves diversity.

## Exam Tips
- Draw GA flow: init → evaluate → select → crossover → mutate → replace → repeat.
- Provide a small example for single-point crossover.

## Practice Questions
1. Encode a scheduling problem and design GA operators for it.
2. Compare roulette vs tournament selection for noisy fitness landscapes.
