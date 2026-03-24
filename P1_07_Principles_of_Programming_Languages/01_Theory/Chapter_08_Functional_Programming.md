# Chapter 8: Functional Programming

## Foundations

Functional programming is based on **mathematical functions**: given the same inputs, a function always produces the same output with no side effects.

### Key Properties

| Property | Description |
|---|---|
| **Referential transparency** | An expression can be replaced by its value without changing program behavior |
| **No side effects** | Functions don't modify external state |
| **Immutability** | Data structures are not modified — new versions are created |
| **First-class functions** | Functions are values: can be stored, passed, and returned |
| **Higher-order functions** | Functions that take or return other functions |
| **Lazy evaluation** | Expressions evaluated only when their values are needed |

### Imperative vs. Functional

| Aspect | Imperative | Functional |
|---|---|---|
| Computation model | Sequence of state changes | Expression evaluation |
| Variables | Mutable containers | Immutable bindings |
| Iteration | Loops (`for`, `while`) | Recursion + higher-order functions |
| Primary operation | Assignment | Function application |
| State management | Shared mutable state | No shared state |
| Concurrency | Difficult (race conditions) | Easier (no shared mutable state) |

---

## Lambda Calculus (Foundation)

All functional languages are rooted in Church's lambda calculus (1930s).

**Lambda expression:** $\lambda x.\ E$ — a function with parameter $x$ and body $E$.

| Operation | Notation | Example |
|---|---|---|
| **Abstraction** | $\lambda x.\ x + 1$ | Define a function |
| **Application** | $(\lambda x.\ x + 1)\ 5 = 6$ | Apply function to argument |
| **Beta reduction** | $(\lambda x.\ E)\ v \to E[x/v]$ | Substitute argument |

### Currying

Converting a multi-argument function into a chain of single-argument functions:

$$f(x, y) = x + y \quad \Rightarrow \quad f = \lambda x.\ \lambda y.\ x + y$$

$$f\ 3\ 5 = (\lambda x.\ \lambda y.\ x + y)\ 3\ 5 = (\lambda y.\ 3 + y)\ 5 = 8$$

Haskell: All functions are curried by default.

---

## Core Functional Features

### First-Class and Higher-Order Functions

```
-- Haskell: map is higher-order (takes a function as argument)
map :: (a -> b) -> [a] -> [b]
map f []     = []
map f (x:xs) = f x : map f xs

map (+1) [1,2,3]  →  [2,3,4]
```

### Common Higher-Order Functions

| Function | Signature (Haskell) | Description | Example |
|---|---|---|---|
| `map` | `(a→b) → [a] → [b]` | Apply function to each element | `map (*2) [1,2,3]` → `[2,4,6]` |
| `filter` | `(a→Bool) → [a] → [a]` | Keep elements satisfying predicate | `filter even [1,2,3,4]` → `[2,4]` |
| `foldl` (reduce) | `(b→a→b) → b → [a] → b` | Accumulate from left | `foldl (+) 0 [1,2,3]` → `6` |
| `foldr` | `(a→b→b) → b → [a] → b` | Accumulate from right | `foldr (:) [] [1,2,3]` → `[1,2,3]` |
| `zip` | `[a] → [b] → [(a,b)]` | Pair elements from two lists | `zip [1,2] ['a','b']` → `[(1,'a'),(2,'b')]` |

### Fold Visualization

```
foldl (+) 0 [1, 2, 3]:

         (+)
        /   \
      (+)    3
     /   \
   (+)    2
  /   \
 0     1

Evaluation: ((0+1)+2)+3 = 6

foldr (+) 0 [1, 2, 3]:

   (+)
  /   \
 1    (+)
     /   \
    2    (+)
        /   \
       3     0

Evaluation: 1+(2+(3+0)) = 6
```

---

## Recursion (Replaces Iteration)

In functional programming, recursion replaces loops.

### Tail Recursion

A recursive call is in **tail position** if it is the last operation in the function. Tail-recursive functions can be optimized by the compiler into loops (constant stack space).

```haskell
-- Not tail-recursive (multiplication after recursive call):
factorial 0 = 1
factorial n = n * factorial (n - 1)

-- Tail-recursive with accumulator:
factorial n = go n 1
  where
    go 0 acc = acc
    go n acc = go (n - 1) (n * acc)
```

---

## Lazy vs. Eager Evaluation

| Aspect | Lazy (Haskell) | Eager (ML, Lisp, Scheme) |
|---|---|---|
| When evaluated | When value is needed | At point of binding |
| Infinite structures | Possible | Not possible |
| Performance | May avoid unnecessary computation | More predictable memory/time |
| Space | Can cause space leaks (unevaluated thunks) | Predictable |

```haskell
-- Lazy evaluation enables infinite lists:
naturals = [1..]              -- infinite list
take 5 naturals  →  [1,2,3,4,5]  -- only computes 5 elements

-- Fibonacci as infinite list:
fibs = 0 : 1 : zipWith (+) fibs (tail fibs)
take 8 fibs  →  [0,1,1,2,3,5,8,13]
```

---

## Pattern Matching

Pattern matching decomposes data structures and selects behavior based on structure:

```haskell
-- Match on list structure:
length []     = 0
length (_:xs) = 1 + length xs

-- Match on algebraic data types:
data Shape = Circle Double | Rectangle Double Double

area (Circle r)      = pi * r * r
area (Rectangle w h) = w * h
```

---

## Type Systems in Functional Languages

### Algebraic Data Types (ADTs)

| Type | Description | Example |
|---|---|---|
| **Sum type** | "OR" — value is one of several variants | `data Bool = True \| False` |
| **Product type** | "AND" — value contains multiple fields | `data Point = Point Double Double` |
| **Recursive type** | References itself | `data List a = Nil \| Cons a (List a)` |

### Hindley-Milner Type Inference

Languages like Haskell and ML can infer types without any annotations:

```haskell
-- No type annotation needed:
double x = x + x
-- Inferred type: Num a => a -> a

compose f g x = f (g x)
-- Inferred type: (b -> c) -> (a -> b) -> a -> c
```

---

## Functional Languages Comparison

| Feature | Haskell | Lisp/Scheme | ML/OCaml | Erlang | Clojure |
|---|---|---|---|---|---|
| Purity | Pure | Impure | Impure | Mostly pure | Mostly pure |
| Typing | Static, strong | Dynamic | Static, strong | Dynamic | Dynamic |
| Evaluation | Lazy | Eager | Eager | Eager | Eager |
| Syntax | Algebraic | S-expressions | ML-like | Erlang | S-expressions |
| Concurrency | STM | Varies | Threads | Actor model | STM + agents |
| Platform | GHC (native) | Various | Native | BEAM VM | JVM |

---

## Monads (Handling Effects in Pure Languages)

Monads provide a structured way to handle side effects (I/O, state, exceptions) in pure functional languages.

```
A monad is a type constructor M with two operations:
  return :: a -> M a          (wrap a value)
  (>>=)  :: M a -> (a -> M b) -> M b  (chain operations)

Common monads:
  Maybe:  computation that might fail
  List:   non-deterministic computation
  IO:     input/output effects
  State:  stateful computation
```

### Maybe Monad Example

```haskell
safeDivide :: Double -> Double -> Maybe Double
safeDivide _ 0 = Nothing
safeDivide x y = Just (x / y)

-- Chaining with >>=:
result = safeDivide 10 2 >>= \r -> safeDivide r 0
-- result = Nothing (short-circuits on division by zero)
```
