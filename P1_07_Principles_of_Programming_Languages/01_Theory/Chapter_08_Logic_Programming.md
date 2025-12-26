# Chapter 08: Logic Programming

## Objectives
- Understand declarative rule-based programming with facts and rules
- Learn unification, resolution, and backtracking search
- Study Prolog semantics and typical program patterns

## Theory
### Foundations
- Knowledge Base: facts, rules (Horn clauses)
- Queries: goals resolved against the KB; SLD resolution

### Unification & Resolution
- Unification: make terms equal by finding substitutions
- Resolution: infer new facts; refutation by contradiction
- Backtracking: explore alternatives when a path fails

### Prolog Idioms
- Recursion over lists/trees; accumulator patterns
- Cut (!) to control backtracking; determinism vs non-determinism
- Negation as failure; caveats and completeness

## Key Terms
- Horn clause, SLD resolution, Unification
- Backtracking, Cut, Negation as failure

## Quick Revision
- Logic programs state what, not how
- Unification binds variables to satisfy goals
- Backtracking systematically explores search space

## Advanced Topics

### Unification Algorithm
- **Input**: two terms s and t
- **Output**: most general unifier (MGU) θ such that sθ = tθ, or fail
- **Occurs check**: prevent infinite types (e.g., X = f(X))
- **Complexity**: nearly linear (inverse Ackermann) with path compression

### SLD Resolution
- **SLD**: Selective Linear Definite clause resolution
- **Select goal from query, match with clause head, unify, resolve body**
- **Refutation proof**: derive empty clause (success) or exhaust search (fail)
- **Depth-first search**: Prolog's standard; complete for finite search spaces

### Cut (!) and Negation
- **Green cut**: prune search without changing logical meaning; optimization
- **Red cut**: changes semantics; non-logical; use sparingly
- **Negation as failure (NAF)**: `\+ Goal` succeeds if Goal fails; not classical negation
- **Limitations**: NAF is non-monotonic; floundering with unbound variables

### Constraint Logic Programming (CLP)
- **CLP(FD)**: finite domains; constraint propagation; labeling
- **CLP(R)**: real arithmetic constraints; linear programming
- **Applications**: scheduling, resource allocation, combinatorial optimization
- **Arc consistency**: prune domains; constraint propagation before search

### Advanced Prolog Techniques
- **Difference lists**: O(1) append; represent list as pair (full, tail)
- **Accumulators**: tail-recursive aggregation; e.g., sum, reverse
- **Meta-predicates**: `findall/3`, `bagof/3`, `setof/3` collect solutions
- **Definite Clause Grammars (DCG)**: syntax sugar for parsing; difference lists implicit

### Tabling / Memoization
- **Avoid recomputing same goals**: store results; answer subsumption
- **XSB, SWI-Prolog tabling**: linear time for many recursive queries (transitive closure)
- **Applications**: graph algorithms, dynamic programming

### Logic Programming Theory
- **Herbrand universe**: all ground terms constructible from program
- **Herbrand base**: all ground atoms
- **Least Herbrand model**: minimal model satisfying all clauses
- **Completeness**: SLD resolution finds all logical consequences
- **Soundness**: derivations are correct
