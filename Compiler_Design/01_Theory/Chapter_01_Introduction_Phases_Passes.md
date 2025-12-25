
# Chapter 01: Introduction, Phases, Passes

## Introduction to Compilers

A compiler is a special program that translates source code written in one programming language (the source language) into another language (the target language), typically machine code that a computer's processor can execute. The main goal of a compiler is to bridge the gap between human-readable code and machine-executable instructions.

## Phases of a Compiler

The compilation process is divided into several phases, each responsible for a specific aspect of translation. The main phases are:

1. **Lexical Analysis (Scanner):**
	- Converts the sequence of characters in the source code into a sequence of tokens.
	- Removes whitespace and comments.
	- Example: Converts `int a = 5;` into tokens: `int`, `a`, `=`, `5`, `;`.

2. **Syntax Analysis (Parser):**
	- Analyzes the token sequence to determine its grammatical structure according to the language's grammar.
	- Produces a parse tree or syntax tree.

3. **Semantic Analysis:**
	- Checks for semantic errors (e.g., type checking, variable declaration).
	- Annotates the syntax tree with type and other information.

4. **Intermediate Code Generation:**
	- Translates the syntax tree into an intermediate representation (IR) that is easier to optimize and translate into machine code.

5. **Code Optimization:**
	- Improves the intermediate code so that faster-running machine code will result.
	- Example: Removing redundant calculations.

6. **Code Generation:**
	- Converts the optimized IR into target machine code or assembly code.

7. **Code Linking and Assembly:**
	- Combines code from different program modules and libraries.
	- Produces the final executable.

## Passes of a Compiler

A **pass** is a traversal of the program, or its intermediate representation, by the compiler. Compilers can be classified as:

- **Single-pass Compiler:** Processes the source code only once. Faster, but less powerful for complex languages.
- **Multi-pass Compiler:** Processes the source code multiple times, allowing for more sophisticated analysis and optimization.

## Bootstrapping

**Bootstrapping** is the process of writing a compiler (or assembler) in the source programming language that it is intended to compile. For example, writing a C compiler in C itself. This technique is useful for self-hosting and porting compilers to new machines.

### Steps in Bootstrapping:
1. Write a simple version of the compiler in another language (e.g., assembly).
2. Use this compiler to write a more advanced version in the target language.
3. Recompile the compiler using itself (self-hosting).

## Summary Table: Phases and Passes

| Phase                | Description                                 | Output                |
|----------------------|---------------------------------------------|-----------------------|
| Lexical Analysis     | Tokenizes source code                       | Tokens                |
| Syntax Analysis      | Parses tokens into syntax tree              | Parse/Syntax Tree     |
| Semantic Analysis    | Checks for semantic errors                  | Annotated Syntax Tree |
| Intermediate Code    | Generates intermediate representation       | IR Code               |
| Optimization         | Improves IR code                            | Optimized IR          |
| Code Generation      | Produces machine/assembly code              | Target Code           |
| Linking & Assembly   | Combines modules, produces executable       | Executable            |

---
**Key Points:**
- Each phase has a specific role in the compilation process.
- Passes refer to how many times the compiler processes the code.
- Bootstrapping enables a compiler to be self-hosted.
