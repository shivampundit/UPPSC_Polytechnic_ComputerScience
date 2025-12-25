
# Formula Sheet

## 1. Regular Expressions
- Identifier: `[a-zA-Z_][a-zA-Z0-9_]*`
- Integer: `[0-9]+`
- Whitespace: `[ \t\n]+`

## 2. DFA State Calculation
- Number of states in DFA for recognizing n-length binary strings: **n+1**

## 3. Parse Tree Nodes
- For a string of length n derived from a grammar with k non-terminals and t terminals:
	- Number of leaf nodes = n (number of tokens)
	- Number of internal nodes = depends on grammar structure

## 4. Three-Address Code (TAC) Format
- `x = y op z` (e.g., `t1 = a + b`)
- `x = op y` (e.g., `t2 = -a`)
- `goto label`, `if x relop y goto label`

## 5. Activation Record Size
- Total stack space = Number of calls × Size of activation record

## 6. Code Optimization Formulas
- **Strength Reduction:** Replace expensive operations with cheaper ones (e.g., `x * 2` → `x << 1`)
- **Constant Folding:** Evaluate constant expressions at compile time (e.g., `3 + 4` → `7`)

## 7. Operator Precedence and Associativity Table
| Operator | Precedence | Associativity |
|----------|------------|--------------|
| * / %    | High       | Left         |
| + -      | Medium     | Left         |
| =        | Low        | Right        |

## 8. Error Recovery
- **Panic Mode:** Skip input until synchronizing token.
- **Phrase-Level:** Insert/replace symbols to correct error.

## 9. Memory Allocation
- **Static:** Compile time
- **Stack:** Function call duration
- **Heap:** Dynamic, until freed

## 10. Useful Definitions
- **Token:** Smallest unit recognized by lexer.
- **Lexeme:** Actual character sequence forming a token.
- **Grammar:** Set of production rules for a language.
- **Parse Tree:** Hierarchical structure showing derivation.

---
**Tip:** Memorize these formulas and definitions for quick problem-solving in exams.
