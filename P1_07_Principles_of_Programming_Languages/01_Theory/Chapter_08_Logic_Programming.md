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

## Exam Tips
- Write small Prolog examples and trace resolution steps
- Explain when to use cut and its pitfalls
- Discuss negation-as-failure limitations

## Practice Questions
1. Write Prolog rules to check if a list is a palindrome.
2. Explain unification with a concrete substitution example.
3. Show backtracking over multiple possible rule matches.
4. Use cut to enforce determinism and discuss trade-offs.
5. Discuss negation-as-failure with a counter-example.
