
# Diagram Descriptions Summary

## 1. Structure of a Compiler
**Diagram:** Shows the flow from Source Program → Lexical Analyzer → Syntax Analyzer → Semantic Analyzer → Intermediate Code Generator → Code Optimizer → Code Generator → Target Program.
**Explanation:** Each block represents a phase. Arrows indicate the flow of data. Symbol Table and Error Handler are accessible by all phases.

## 2. DFA for Identifier Recognition
**Diagram:** States connected by arrows, starting from initial state. Accepting state reached after a letter/underscore followed by letters/digits/underscores.
**Explanation:** DFA transitions show how identifiers are recognized in lexical analysis. Non-accepting states represent invalid identifiers.

## 3. Parse Tree vs. Abstract Syntax Tree (AST)
**Diagram:** Parse tree shows all grammar rules; AST is a simplified tree with only essential constructs.
**Explanation:** Parse tree is detailed, showing every production. AST omits unnecessary nodes, focusing on program structure for further analysis.

## 4. Activation Record (Stack Frame)
**Diagram:** Box divided into sections: Return Address, Parameters, Local Variables, Control Link, Access Link.
**Explanation:** Shows memory layout for a function call. Each function call gets a new activation record on the stack.

## 5. Symbol Table Structure
**Diagram:** Table with columns: Name, Type, Scope, Address, Value.
**Explanation:** Used by the compiler to store and retrieve information about identifiers efficiently.

## 6. Intermediate Code Forms
**Diagram:** Examples of Three-Address Code (TAC), Quadruples, Triples.
**Explanation:** Shows how high-level statements are broken into simpler instructions for optimization and code generation.

## 7. Peephole Optimization
**Diagram:** Sequence of instructions before and after optimization.
**Explanation:** Illustrates how small code segments are improved by removing redundancies or replacing inefficient instructions.

## 8. Loop Optimization Techniques
**Diagram:** Loop before and after unrolling/invariant code motion.
**Explanation:** Shows how moving invariant code outside the loop or unrolling improves performance.

## 9. Error Recovery Flow
**Diagram:** Flowchart showing detection, reporting, and recovery from errors.
**Explanation:** Outlines the steps a compiler takes to handle errors and continue processing.

---
**Tip:** Practice drawing and explaining these diagrams for exam success.
