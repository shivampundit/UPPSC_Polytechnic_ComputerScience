
# Chapter 05: Syntax-Directed Translation - MCQs

### 1. In syntax-directed translation, what is an attribute?
A) A grammar symbol  
B) A value associated with a grammar symbol  
C) A production rule  
D) A parsing technique  
**Answer:** B) A value associated with a grammar symbol

### 2. Which of the following is true about synthesized attributes?
A) They are computed from the attributes of parent nodes  
B) They are computed from the attributes of child nodes  
C) They are always inherited  
D) They are not used in S-attributed definitions  
**Answer:** B) They are computed from the attributes of child nodes

### 3. What is an S-attributed definition?
A) A syntax-directed definition using only inherited attributes  
B) A syntax-directed definition using only synthesized attributes  
C) A definition with both inherited and synthesized attributes  
D) A definition with no attributes  
**Answer:** B) A syntax-directed definition using only synthesized attributes

### 4. Which of the following is a key advantage of L-attributed definitions?
A) They can be evaluated in a single left-to-right traversal  
B) They require multiple passes  
C) They do not allow inherited attributes  
D) They are only used for code generation  
**Answer:** A) They can be evaluated in a single left-to-right traversal

### 5. In a translation scheme, semantic actions are:
A) Attached to the left side of productions  
B) Embedded within the right side of productions  
C) Only used for error handling  
D) Not executed during parsing  
**Answer:** B) Embedded within the right side of productions

### 6. Which of the following is NOT an application of syntax-directed translation?
A) Expression evaluation  
B) Type checking  
C) Register allocation  
D) Code generation  
**Answer:** C) Register allocation

### 7. Consider the following production: E → E1 + T { E.val = E1.val + T.val }. What does this semantic rule represent?
A) Inherited attribute computation  
B) Synthesized attribute computation  
C) Error handling  
D) Code optimization  
**Answer:** B) Synthesized attribute computation

### 8. Which of the following statements about translation schemes is correct?
A) They cannot be used for code generation  
B) They allow semantic actions to be executed during parsing  
C) They are only used in lexical analysis  
D) They are not related to syntax-directed definitions  
**Answer:** B) They allow semantic actions to be executed during parsing

### 9. In L-attributed definitions, inherited attributes can be computed from:
A) Only the parent node  
B) Only the left siblings and parent node  
C) Only the right siblings  
D) Any node in the parse tree  
**Answer:** B) Only the left siblings and parent node

### 10. Which of the following best describes a syntax-directed definition (SDD)?
A) A grammar with only terminals  
B) A grammar with attributes and rules for computing them  
C) A grammar with no semantic rules  
D) A grammar used only for parsing  
**Answer:** B) A grammar with attributes and rules for computing them

### 11. Dependency graphs in attribute evaluation are used to:
A) Represent token sequences  
B) Show dependencies between attributes for evaluation order  
C) Generate machine code  
D) Handle lexical errors  
**Answer:** B) Show dependencies between attributes for evaluation order

### 12. Circular attributes occur when:
A) Attributes have no dependencies  
B) Attribute dependencies form cycles requiring iterative evaluation  
C) All attributes are synthesized  
D) Parsing fails  
**Answer:** B) Attribute dependencies form cycles requiring iterative evaluation

### 13. Type inference in compilers refers to:
A) Explicitly declaring all types  
B) Automatically deducing types without explicit annotations  
C) Ignoring types  
D) Runtime type checking only  
**Answer:** B) Automatically deducing types without explicit annotations

### 14. The Hindley-Milner algorithm is used for:
A) Lexical analysis  
B) Type inference in functional languages  
C) Code optimization  
D) Error recovery  
**Answer:** B) Type inference in functional languages

### 15. Three-Address Code (TAC) has the property that:
A) Each statement has at most three operands  
B) Each statement has exactly three lines  
C) It is machine code  
D) It contains no variables  
**Answer:** A) Each statement has at most three operands

### 16. Static Single Assignment (SSA) form requires that:
A) Variables can be assigned multiple times  
B) Each variable is assigned exactly once  
C) No variables are used  
D) All assignments are dynamic  
**Answer:** B) Each variable is assigned exactly once

### 17. Quadruples and triples are:
A) Types of parse trees  
B) Representations for intermediate code  
C) Lexical tokens  
D) Error messages  
**Answer:** B) Representations for intermediate code

### 18. Semantic actions in translation schemes are executed:
A) Before parsing  
B) During parsing when productions are matched  
C) Only after parsing completes  
D) Never  
**Answer:** B) During parsing when productions are matched

### 19. Parametric polymorphism refers to:
A) Functions working with multiple unrelated types  
B) Generic types allowing code to work with any type  
C) Dynamic typing  
D) No type checking  
**Answer:** B) Generic types allowing code to work with any type

### 20. Which of the following is an application of syntax-directed translation?
A) Lexical tokenization  
B) Intermediate code generation  
C) Linking object files  
D) Memory allocation during runtime  
**Answer:** B) Intermediate code generation
