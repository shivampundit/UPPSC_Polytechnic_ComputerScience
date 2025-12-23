# Flowcharts Summary - Discrete Structures & Theory of Logic

## Proof by Induction Flowchart
```
Start: Want to prove P(n) for all n ∈ ℕ
  ↓
Prove Base Case: P(1) is true
  ↓
Inductive Hypothesis: Assume P(k) is true
  ↓
Inductive Step: Prove P(k+1) is true using P(k)
  ↓
Conclusion: By induction, P(n) true for all n ∈ ℕ (END)
```

## Proof by Contradiction Flowchart
```
Start: Want to prove P
  ↓
Assume ¬P (opposite of P)
  ↓
Apply logical reasoning
  ↓
Derive consequences
  ↓
Reach contradiction?
  ↓ Yes
Assumption ¬P must be false
  ↓
Therefore P must be true (END)
```

## Choosing Proof Method Flowchart
```
Start: Need to prove P ⇒ Q
  ↓
Can you directly derive Q from P?
  ↓ Yes → Direct Proof
  ↓ No
Does statement involve natural numbers?
  ↓ Yes → Try Induction
  ↓ No
Is ¬Q easier to work with than Q?
  ↓ Yes → Contrapositive
  ↓ No
Can you assume ¬Q and derive contradiction?
  ↓ Yes → Contradiction
  ↓ No
Are there distinct cases?
  ↓ Yes → Proof by Cases
```

## Determining Function Type Flowchart
```
Start: Given function f: A → B
  ↓
Does each input map to exactly one output?
  ↓ No → Not a function (STOP)
  ↓ Yes → It's a function
  ↓
Do different inputs give different outputs?
  ↓ Yes → Injective
  ↓ No → Not injective
  ↓
Is every element in B mapped?
  ↓ Yes → Surjective (and injective = Bijective)
  ↓ No → Just Injective
```

## BFS Algorithm Flowchart
```
Start: Given graph G and source vertex s
  ↓
Mark s as visited
  ↓
Enqueue s
  ↓
While queue not empty:
  ↓
  Dequeue vertex v
  ↓
  For each unvisited neighbor w of v:
    ↓
    Mark w as visited
    ↓
    Enqueue w
  ↓
Queue empty? → END
```

## DFS Algorithm Flowchart
```
Start: Given graph G and source vertex s
  ↓
Mark s as visited
  ↓
For each unvisited neighbor v of s:
  ↓
  Recursively call DFS(v)
  ↓
All neighbors processed? → END
```

---

[🏠 Back to Main](../README.md)
