# Phases of Compiler

**Educational Compiler Pipeline Implementation**  
A C++ demonstration of core compiler phases — lexical analysis, syntax validation, parse tree construction, and infix-to-postfix translation — built as a hands-on learning tool for understanding how source code transforms into intermediate representations.

[![C++](https://img.shields.io/badge/C++-17-00599C.svg?logo=cplusplus&logoColor=white)](https://isocpp.org)
[![GCC](https://img.shields.io/badge/Compiler-GCC-4B8BBE.svg?logo=gcc&logoColor=white)](https://gcc.gnu.org)
[![Lexical Analysis](https://img.shields.io/badge/Phase-Lexer-2D3748.svg)](https://en.wikipedia.org/wiki/Lexical_analysis)
[![Parsing](https://img.shields.io/badge/Phase-Parser-2D3748.svg)](https://en.wikipedia.org/wiki/Parsing)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 🛠 Tech Stack

**Core Language & Build**
- C++17 — Modern syntax with STL containers, smart pointers, and range-based loops
- GCC/g++ — Native compilation with no external dependencies or build systems
- Modular architecture — Separated `lexical_analyzer.cpp`, `syntax_analyzer.cpp`, and `compiler.cpp` for clarity

**Compiler Phases Implemented**
- **Lexical Analysis** — Tokenizer that scans input strings and classifies characters into tokens (identifiers, operators, literals, parentheses)
- **Syntax Analysis** — Recursive-descent parser that validates expression grammar and constructs an in-memory parse tree
- **Infix-to-Postfix Conversion** --Shunting-yard algorithm implementation for generating Reverse Polish Notation (RPN) output

**Data Structures & Algorithms**
- `std::vector` and `std::string` — Dynamic token streams and expression handling
- Stack-based evaluation — Core to both parsing and postfix conversion logic
- Grammar rules — Simple arithmetic expression grammar: `E → E+T | T`, `T → T*F | F`, `F → (E) | id`

**User Interface**
- Console-based CLI — Interactive terminal prompt for entering expressions and viewing phase-by-phase output
- Structured output — Clear token lists, parse tree traces, and final postfix results for educational inspection

## ✨ Key Features

- **Three-Phase Pipeline** — End-to-end demonstration: tokenize → parse → convert, with optional phase-by-phase output
- **Lexical Analyzer** — Robust tokenization supporting multi-digit numbers, variables, and standard arithmetic operators (`+`, `-`, `*`, `/`, `^`)
- **Syntax Validator** — Detects malformed expressions (mismatched parentheses, invalid operator placement) with descriptive error messages
- **Parse Tree Construction** — Builds and traverses an expression tree to visualize hierarchical operator precedence
- **Infix-to-Postfix Engine** — Implements Dijkstra's Shunting-yard algorithm with operator precedence and associativity handling
- **Educational Output** — Prints intermediate results after each phase to help learners trace compiler behavior
- **Zero Dependencies** — Pure C++ standard library; compiles and runs on any platform with GCC or Clang

## 📸 Demo

![Compiler Phases](https://github.com/atandritC/Project-Demos/blob/main/Compiler.gif)

## 🏗 Architecture

- **Modular File Structure** — `lexical_analyzer.cpp` (tokenization), `syntax_analyzer.cpp` (parsing + tree), `compiler.cpp` (main driver + postfix)
- **Token Stream Pipeline** — Input string → character scanner → token vector → parser → parse tree → postfix converter → output
- **Grammar-Driven Parsing** — Recursive-descent functions (`parseExpression()`, `parseTerm()`, `parseFactor()`) mirror formal grammar rules
- **Operator Precedence Table** — Hardcoded precedence/associativity map drives Shunting-yard stack decisions
- **Error Propagation** — Early termination with context-rich messages when lexical or syntax errors are detected
- **Stateless Design** — Each compilation run is independent; no global state or file I/O beyond stdin/stdout

## ⚙️ How to Run Locally

No package managers, no CMake — just a C++ compiler and a terminal.

```bash
# Clone the repository
git clone https://github.com/atandritC/Phases-of-Compiler.git
cd Phases-of-Compiler

# Compile all source files into a single executable
g++ -std=c++17 -Wall -Wextra -o compiler compiler.cpp lexical_analyzer.cpp syntax_analyzer.cpp

# Run the compiler
./compiler

# When prompted, enter an arithmetic expression:
# Example: a+b*c
```

> 💡 **Supported Expressions**: Variables (a-z), integers, parentheses, and operators `+`, `-`, `*`, `/`, `^`.  
> Example valid inputs: `a+b`, `(x+y)*z`, `3+4*2/(1-5)^2`

> 🔧 **Compiler Flags**: Use `-O2` for optimized builds or `-g` for debugging symbols during development.

## 🧠 Challenges Faced & Solutions

| Challenge | Solution |
|---|---|
| Handling multi-character tokens (e.g., multi-digit numbers, multi-letter identifiers) | Implemented a lookahead scanner in the lexer that consumes consecutive digits/letters into a single token |
| Ensuring correct operator precedence during parsing and conversion | Used explicit precedence levels in both recursive-descent parser and Shunting-yard algorithm; `^` right-associative, others left |
| Building a parse tree that accurately reflects expression hierarchy | Designed tree nodes with `value`, `left`, and `right` pointers; recursive construction mirrors grammar recursion |
| Providing clear error messages for syntax issues | Added context tracking (position, expected token) in parser; errors include snippet of input and suggested fix |
| Managing stack operations in postfix conversion without overflow | Used `std::stack` with size checks; validated expression balance before conversion to prevent runtime errors |
| Keeping output readable for educational purposes | Added phase separators, indentation for tree traversal, and labeled sections for tokens/parse/postfix output |

## 📈 What I Learned

- Implementing core compiler theory concepts (tokenization, parsing, intermediate code generation) in practical C++
- Designing recursive-descent parsers that directly encode formal grammar rules into function calls
- Applying the Shunting-yard algorithm to handle operator precedence and associativity correctly
- Structuring multi-file C++ projects with clear separation of concerns and minimal coupling
- Building educational tools that balance correctness with transparency — showing intermediate steps for learning
- Debugging compiler pipelines by tracing token streams and tree structures before final output

## 🤝 Contributing

Contributions are welcome! To get started:

1. Fork the repo and create your feature branch:  
   `git checkout -b feature/AmazingFeature`
2. Commit your changes:  
   `git commit -am 'Add some AmazingFeature'`
3. Push to the branch:  
   `git push origin feature/AmazingFeature`
4. Open a Pull Request with a clear description of your changes

**Guidelines**:
- Follow modern C++ style (RAII, `const` correctness, meaningful variable names)
- Add comments for complex parsing logic or tree traversal algorithms
- Test with edge cases: empty input, deeply nested parentheses, invalid operators
- Preserve the educational output format unless enhancing clarity
