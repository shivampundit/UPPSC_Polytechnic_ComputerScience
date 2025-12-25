
# Chapter 05: Syntax-Directed Translation

## Introduction

Syntax-directed translation (SDT) is a method of specifying the translation of programming languages by attaching semantic rules to the grammar productions. These rules describe how to compute values (attributes) associated with the symbols in the grammar.

## Attributes

Attributes are values associated with grammar symbols. There are two types:
- **Synthesized Attributes:** Computed from the attributes of the children nodes in the parse tree.
- **Inherited Attributes:** Computed from the attributes of parent and/or sibling nodes.

## Syntax-Directed Definitions (SDD)

An SDD is a context-free grammar with attributes and rules for computing the values of those attributes.

### Example:
```
E → E1 + T   { E.val = E1.val + T.val }
E → T        { E.val = T.val }
T → num      { T.val = num.lexval }
```

## S-Attributed and L-Attributed Definitions

- **S-Attributed Definition:** Uses only synthesized attributes. Can be evaluated in a single bottom-up traversal.
- **L-Attributed Definition:** Allows both synthesized and inherited attributes, but inherited attributes are restricted to certain forms. Can be evaluated in a single left-to-right traversal.

## Translation Schemes

A translation scheme embeds program fragments (actions) within the right side of productions. These actions are executed when the corresponding production is used during parsing.

### Example:
```
E → E1 + T   { print("+") }
E → T
T → num      { print(num.lexval) }
```

## Applications
- Expression evaluation
- Code generation
- Type checking

## Summary Table

| Concept         | Description                                      |
|-----------------|--------------------------------------------------|
| SDT             | Attaching semantic rules to grammar productions  |
| S-Attributed    | Only synthesized attributes                      |
| L-Attributed    | Synthesized and restricted inherited attributes  |
| Translation Scheme | Grammar with embedded semantic actions         |

---
**Key Points:**
- SDT enables translation and semantic analysis during parsing.
- SDDs and translation schemes are essential for compiler implementation.
