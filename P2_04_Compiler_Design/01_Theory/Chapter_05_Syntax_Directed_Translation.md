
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

## Advanced Topics

### Attribute Grammar Evaluation
- **Dependency Graphs:** Represent dependencies between attributes; enable parallel evaluation.
- **Evaluation Orders:** Topological sort of dependency graph determines evaluation sequence.
- **Circular Attributes:** Some attributes may have circular dependencies; require iterative evaluation (e.g., type inference with recursive types).

### Type Checking and Inference
- **Type Systems:** Static (compile-time) vs. dynamic (runtime) typing.
- **Type Inference:** Automatically deduce types without explicit annotations (Hindley-Milner algorithm in ML/Haskell).
- **Polymorphism:** Generic types, parametric polymorphism, ad-hoc polymorphism (overloading).
- **Subtyping:** Inheritance hierarchies and subtype relations.

### Intermediate Code Generation
- **Three-Address Code (TAC):** Statements like `t1 = a + b`, `t2 = t1 * c`; at most three operands.
- **Quadruples:** Four-field records (operator, arg1, arg2, result); compact representation.
- **Triples:** Three-field records omit result; use implicit positions.
- **SSA Form:** Each variable assigned exactly once; facilitates optimization.

### Code Generation for Expressions
- **Postfix Notation:** Evaluate expressions using a stack.
- **Register Allocation:** Assign temporary variables to registers; minimize memory access.
- **Instruction Selection:** Choose efficient instruction sequences for target architecture.

### Semantic Actions and Side Effects
- **Symbol Table Management:** Insert/lookup identifiers during semantic analysis.
- **Error Reporting:** Generate meaningful error messages for semantic violations.
- **Code Emission:** Generate IR or target code incrementally during parsing.

### Advanced SDT Applications
- **Just-In-Time (JIT) Compilation:** Emit machine code directly during parsing/interpretation.
- **Incremental Compilation:** Update only affected parts when code changes.
- **Language-Integrated Queries (LINQ):** Translate embedded queries into database or data structure operations.
