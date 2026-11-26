<div align="center">

<img src="assets/compiler-phases-banner.svg" alt="Phases of Compiler — a C++ expression-processing pipeline" width="100%" />

<br />

[![Watch the demo](https://img.shields.io/badge/WATCH_THE_DEMO-Compiler_phases-476C9B?style=for-the-badge&logo=youtube&logoColor=white)](https://raw.githubusercontent.com/atandritC/Project-Demos/main/Compiler.gif)

<br />

`C++` &nbsp; · &nbsp; `LEXICAL ANALYSIS` &nbsp; · &nbsp; `RECURSIVE-DESCENT PARSING` &nbsp; · &nbsp; `POSTFIX`

</div>

<br />

> **The idea** &nbsp; Follow an expression as it moves through a small C++ compiler exercise: token output, recursive parsing, a generated parse-tree file, and an infix-to-postfix result.

## ◈ Explore

<div align="center">

| &nbsp;01&nbsp; **The pipeline** | &nbsp;02&nbsp; **Compiler flow** | &nbsp;03&nbsp; **Run locally** | &nbsp;04&nbsp; **Current scope** |
|:---:|:---:|:---:|:---:|
| [Implemented phases](#implemented-phases) | [How it works](#compiler-flow) | [Build and run](#run-locally) | [Limitations](#current-scope) |

</div>

## Implemented phases

This project is a compact, console-based demonstration of expression processing—not a compiler for a complete programming language. Its C++ source is split into a lexical analyzer, syntax analyzer, and a small driver program.

- **Lexical analysis** scans characters and prints recognized operators, keywords, numbers, and identifier-like strings.
- **Expression checking and parsing** checks a limited input form, then recursive-descent routines build an in-memory tree for arithmetic expressions and a few statement forms.
- **Parse-tree output** writes the tree as Graphviz DOT text to `parse_tree.dot`.
- **Infix-to-postfix conversion** applies operator precedence to produce a postfix string for the expression.

The phases are exposed for learning and inspection. The current implementation has limitations described below, so treat it as an educational starting point rather than a production compiler or a general-purpose parser.

## Compiler flow

```mermaid
flowchart LR
  INPUT["Expression entered in console"] --> CHECK["Limited expression check"]
  CHECK -->|"Accepted"| LEX["Lexical analyzer prints token categories"]
  LEX --> PARSE["Recursive-descent parser builds a tree"]
  PARSE --> DOT["Write parse_tree.dot"]
  PARSE --> POSTFIX["Convert infix expression to postfix"]
  DOT --> OUTPUT["Inspect generated tree description"]
  POSTFIX --> OUTPUT2["Print postfix expression"]
  CHECK -->|"Rejected"| ERROR["Print Invalid expression"]
```

The DOT file can be rendered with Graphviz if installed:

```sh
dot -Tsvg parse_tree.dot -o parse_tree.svg
```

## Run locally

You need a C++ compiler with C++17 support, such as `g++` or `clang++`. The project uses only the standard library.

```sh
git clone https://github.com/atandritC/Phases-of-Compiler.git
cd Phases-of-Compiler
g++ -std=c++17 -Wall -Wextra -o compiler \
  compiler.cpp lexical_analyzer.cpp syntax_analyzer.cpp
./compiler
```

At the prompt, enter a short arithmetic expression such as:

```text
a+b*c
```

The program prints lexical classifications and the postfix expression, and creates `parse_tree.dot` in the current directory. The parser’s arithmetic precedence is `*` and `/` before `+` and `-`; although the postfix converter includes a precedence value for `^`, exponentiation is not part of the recursive-descent arithmetic grammar.

## Project files

| File | Role |
|---|---|
| `compiler.cpp` | Reads input, calls validation and lexical output, builds the parse tree, writes DOT, and prints postfix output. |
| `lexical_analyzer.cpp` / `.h` | Character checks, keyword and token classification, and lexical output. |
| `syntax_analyzer.cpp` / `.h` | Expression check, recursive-descent tree construction, DOT traversal, and postfix conversion. |

## Current scope

This repository is intentionally small, and its implementation does not support every feature suggested by a full compiler pipeline:

- The expression validator and parser do not share a complete formal grammar, so some inputs may be accepted and then parsed incorrectly.
- The parser has routines for statement forms such as `if`, `while`, `for`, blocks, and assignment, but the main program’s input check and output path are primarily expression-oriented.
- The postfix converter processes characters rather than token objects; multi-character identifiers and numeric literals are therefore not preserved as single operands.
- The code does not generate machine code or execute the parsed program. The DOT file is a tree description, not an image unless rendered separately with Graphviz.
- Error handling and memory cleanup are minimal, and this is not hardened for arbitrary or malformed input.

These constraints make the project useful for tracing the basic ideas—classification, precedence, recursive parsing, and tree output—while leaving clear paths for improvement.

## Built with

**Language:** C++17<br />
**Libraries:** C++ standard library<br />
**Build:** `g++` or `clang++`<br />
**Optional visualization:** Graphviz for rendering `parse_tree.dot`

---

<div align="center">

**Phases of Compiler** · A small, inspectable walk through expression processing.

</div>
