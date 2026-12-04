# ZARA Interpreter Engine

A tree-walking interpreter for ZARA, a small scripting language, written in plain Java with no dependencies.

![Java](https://img.shields.io/badge/Java-9%2B-ED8B00?logo=openjdk&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)

> Looking for the browser version? [Zara-Interpreter-IDE](https://github.com/ISHANT57/Zara-Interpreter-IDE) wraps a copy of this interpreter in a Spring Boot + React web IDE. Live demo: https://zara-interpreter-ide-zbaf.onrender.com

## Overview

ZARA (**Z**ero-ceremony **A**rithmetic and **R**easoning **A**ssembler) is a minimal language with variables, arithmetic, strings, conditionals and counted loops. This repository holds the core engine: a hand-written tokenizer, a recursive-descent parser that builds an AST, and an interpreter that executes it against a variable environment. You write a `.zara` file and run it from the command line. It was built as a team project for the Advanced OOP in Java course at Sitare University.

## Language features

- `set` for variables: `set x = 10`. Values are numbers (stored as doubles) or strings.
- `show` prints any expression. Whole numbers print without a decimal point (`16`, not `16.0`).
- Arithmetic `+ - * /` with `*` and `/` binding tighter than `+` and `-`, and parentheses for grouping.
- Double-quoted strings with escapes `\" \n \t \\`. `+` concatenates when either side is a string.
- Comparisons `>`, `<` and `==`, which produce `true` or `false`.
- `when <condition>:` runs the next statement if the condition is true; an optional `else:` runs one statement otherwise.
- `loop <n>:` repeats its body `n` times (`n` must be a non-negative integer literal).
- Errors are reported with a message, e.g. `[ZARA ERROR] Variable not defined: x`.

```zara
set name = "ZARA"
set score = 85
show "Hello, " + name
show (score + 15) / 2

when score > 50:
    show "Pass"
else:
    show "Fail"

set i = 1
loop 3:
    show i * i
    set i = i + 1
```

Output:

```
Hello, ZARA
50
Pass
1
4
9
```

### Current limitations

The language is deliberately small. These are worth knowing before you write a program:

- No comments: `#` is rejected by the tokenizer.
- Indentation and newlines are ignored. A `when` or `else` branch is a single statement, and a `loop` body runs to the end of the file, so put loops last.
- `>`, `<` and `==` share precedence with `+` and `-` (evaluated left to right), so use parentheses in mixed expressions.
- No unary minus (`set x = -1` fails), no `>=`, `<=`, `!=`, functions, or arrays.

## Tech stack

- Java (JDK 9 or newer), standard library only
- No build tool: compiled directly with `javac`

## How it works

```mermaid
flowchart LR
    A[".zara source"] --> B["Tokenizer<br/>source to tokens"]
    B --> C["Parser<br/>tokens to AST"]
    C --> D["Interpreter<br/>executes instructions"]
    D --> E["Environment<br/>variable store"]
    D --> F["stdout"]
```

1. **Tokenizer** (`Tokenizer.java`) scans the source character by character and emits `Token`s: keywords (`set`, `show`, `when`, `else`, `loop`), numbers, strings, identifiers and operators, each with its line number.
2. **Parser** (`Parser.java`) is a recursive-descent parser. Statements become `Instruction` objects (`AssignInstruction`, `PrintInstruction`, `IfInstruction`, `RepeatInstruction`); expressions become `Expression` nodes (`NumberNode`, `StringNode`, `VariableNode`, `BinaryOpNode`).
3. **Interpreter** (`Interpreter.java`) runs the pipeline and calls `execute()` on each instruction. Expressions are evaluated recursively through `evaluate()`, reading and writing variables in an `Environment` (a `HashMap`).

`Main.java` is the CLI entry point: it reads the file, runs it, and prints any error.

## Getting started

**Prerequisites:** JDK 9 or newer (`java -version` to check). Nothing else.

```bash
git clone https://github.com/ISHANT57/ZARA-Interpreter-Engine.git
cd ZARA-Interpreter-Engine

# compile
javac -d out src/*.java

# run a sample program
java -cp out Main examples/program1_arithmetic.zara
```

Expected output:

```
╔══════════════════════════════╗
║    ZARA Language Interpreter  ║
║    Version 1.0                ║
╚══════════════════════════════╝

>>> Running: examples/program1_arithmetic.zara

16

>>> Done!
```

The other samples are `program2_strings.zara`, `program3_conditional.zara` and `program4_loop.zara`.

### Tests

The repo has two small test harnesses that print their results to the console:

```bash
java -cp out TokenizerTest    # prints the token stream for a few inputs
java -cp out ExpressionTest   # evaluates x + y * 2 and checks it equals 16
```

## Project structure

```
ZARA-Interpreter-Engine/
├── src/            # all Java sources: Main, Tokenizer, Parser, Interpreter,
│                   # Environment, AST nodes, instructions, test harnesses
├── examples/       # sample .zara programs
├── ZaraB/          # design notes, bug analyses, proposed features, viva prep
└── ZARA_SYNTAX.md  # short language reference
```

## Roadmap

Ideas and fixes written up in `ZaraB/` but not yet in the engine:

- Separate precedence levels for comparisons and arithmetic
- Block-scoped bodies for `when` and `loop` (correct nested loops)
- A loop iteration limit / execution timeout
- Arrays, string slicing, functions and dictionaries
