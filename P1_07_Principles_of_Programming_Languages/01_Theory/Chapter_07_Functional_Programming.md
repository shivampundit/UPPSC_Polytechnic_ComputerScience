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

## Advanced Topics

### Lambda Calculus Foundations
- **Syntax**: Variables (x), Abstractions (λx. e), Applications (e₁ e₂)
- **Beta-reduction**: (λx. e) v → e[v/x] (substitute v for x in e)
- **Alpha-conversion**: rename bound variables to avoid capture
- **Eta-conversion**: λx. f x ≡ f (if x not free in f)
- **Church encodings**: booleans, numbers, pairs, lists encoded as functions
- **Fixed-point combinator (Y)**: Y f = f (Y f); enables recursion without names

### Evaluation Strategies
- **Normal order**: leftmost-outermost redex; guarantees termination if any strategy does
- **Applicative order**: leftmost-innermost; eager, may not terminate
- **Call-by-name**: no reduction inside abstractions; duplicates work
- **Call-by-need**: call-by-name + sharing; Haskell's lazy evaluation

### Persistent Data Structures
- **Immutability**: old versions remain accessible
- **Structural sharing**: new structure reuses unchanged parts
- **Examples**: lists (cons), trees (path copying), finger trees, HAMT (hash array mapped trie)
- **Performance**: logarithmic updates often; amortized via versioning

### Algebraic Data Types (ADTs) & GADTs
- **Sum types (variants)**: `data Maybe a = Nothing | Just a`
- **Product types (records)**: tuples, structs
- **Recursive ADTs**: lists, trees
- **GADTs (Generalized ADTs)**: constrain type parameters; `data Expr a where`

### Type Classes & Higher-Kinded Types
- **Type classes**: Eq, Ord, Show, Functor, Applicative, Monad
- **Kind system**: `*` (concrete type), `* -> *` (type constructor)
- **Higher-kinded polymorphism**: abstract over type constructors
- **Associated types / type families**: computed types within type classes

### Monads & Functors
- **Functor**: `fmap :: (a -> b) -> f a -> f b`; preserves structure
- **Applicative**: `pure`, `<*>`; independent effects
- **Monad**: `return`, `>>=` (bind); sequential effects; obey laws (left/right identity, associativity)
- **Monad transformers (StateT, ReaderT, ExceptT)**: stack multiple effects
- **Free monads**: interpret effects; separate description from execution

### Laziness & Strictness
- **Thunks**: unevaluated expressions; forced on demand
- **WHNF (Weak Head Normal Form)**: outermost constructor/lambda evaluated
- **Space leaks**: accumulation of thunks; fix via strictness annotations (!), seq, `$!`
- **Infinite data structures**: `[1..]`; consumed incrementally

### Advanced Patterns
- **Fold/Catamorphisms**: generalized recursion on ADTs; `foldr`, `foldl`, `foldMap`
- **Unfold/Anamorphisms**: build structures from seed
- **Hylomorphisms**: unfold then fold; refold
- **Zippers**: traverse/update immutable structures efficiently
- **Lenses/Optics**: composable accessors/updaters for nested data
