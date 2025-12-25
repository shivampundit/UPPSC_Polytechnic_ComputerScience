# Chapter 07: Functional Programming

## Objectives
- Learn pure functions, immutability, and higher-order functions
- Understand lambda calculus basics and recursion patterns
- Study laziness, pattern matching, and type classes

## Theory
### Core Concepts
- Pure Functions: no side effects, referential transparency
- Immutability: data not mutated; use persistent data structures
- Higher-Order Functions: map, filter, reduce; function composition

### Lambda Calculus & Recursion
- Variables, abstractions (λx. e), applications; beta-reduction
- Recursion & Fixed Points; tail recursion; combinators (Y)

### Advanced Features
- Laziness: delayed evaluation; infinite lists; thunks
- Pattern Matching & Algebraic Data Types: sum/product types
- Type Classes: ad-hoc polymorphism (e.g., Eq, Ord, Show)
- Monads: sequencing effects; Maybe, Either, IO

## Key Terms
- Referential transparency, Persistent structures
- Lambda calculus, Beta-reduction
- ADTs, Type classes, Monads

## Quick Revision
- Composition and HOFs enable concise transformations
- Laziness allows elegant definitions and avoids unnecessary work
- Monads structure side effects in pure languages

## Exam Tips
- Show map/filter/reduce on a list with results
- Explain monads with a simple Maybe chain
- Derive a beta-reduction step-by-step

## Practice Questions
1. Demonstrate higher-order functions with list processing.
2. Explain laziness and its benefits/drawbacks.
3. Define ADTs and show pattern matching on variants.
4. Describe type classes and give an instance example.
5. Explain monads and write a simple bind/return example.
