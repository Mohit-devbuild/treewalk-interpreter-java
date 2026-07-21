# jlox - A Tree-Walk Interpreter in Java

## Overview

jlox is a complete tree-walk interpreter for the Lox programming language, implemented from scratch in Java.

The project explores the core architecture behind programming language runtimes by implementing the complete pipeline from source code analysis to program execution.

The interpreter includes lexical analysis, recursive descent parsing, abstract syntax tree construction, static resolution, runtime environments, function execution, and object-oriented features.

Rather than directly executing source code, jlox transforms programs through multiple structured representations, allowing each stage of the language implementation to remain modular and extensible.

## Interpreter Architecture

A Lox program moves through the following execution pipeline:

```text
Source Code
     |
     v
Scanner
     |
     v
Token Stream
     |
     v
Parser
     |
     v
Abstract Syntax Tree (AST)
     |
     v
Resolver
     |
     v
Interpreter
     |
     v
Runtime Execution
```

Each stage has a dedicated responsibility:

- The scanner converts raw source code into tokens.
- The parser converts tokens into an AST representation.
- The resolver performs static analysis and resolves variable scopes before execution.
- The interpreter evaluates the resolved AST and executes the program using the runtime environment.

## Implemented Features

jlox supports a complete set of language features, including:

### Language Processing

- Lexical analysis with custom tokenization
- Recursive descent parsing
- Abstract Syntax Tree generation
- Syntax error reporting and recovery

### Runtime Execution

- Expression evaluation
- Statement execution
- Variables and lexical scoping
- Block scope management
- Runtime error handling

### Functions

- User-defined functions
- Function calls
- Return statements
- First-class functions
- Closures

### Object-Oriented Programming

- Classes
- Class instances
- Methods
- Constructors
- Inheritance
- `this` references
- `super` method resolution

## Core Components

### Scanner

The scanner performs lexical analysis by converting source code into a stream of tokens.

It recognizes identifiers, keywords, literals, operators, and comments while tracking line numbers for meaningful error reporting.

---

### Parser

The parser uses recursive descent parsing to transform tokens into an Abstract Syntax Tree.

Each grammar rule is represented through dedicated parsing logic, keeping the language structure clear and making future extensions easier.

---

### Resolver

The resolver performs static analysis before execution.

It determines variable scope depth and resolves lexical references before execution, allowing the interpreter to perform efficient variable lookup during runtime.

---

### Interpreter

The interpreter evaluates AST nodes using the Visitor pattern.

This separates language representation from execution behavior and keeps the interpreter modular as new language features are introduced.

---

### Runtime System

The runtime system manages:

- Variable environments
- Function calls
- Closures
- Classes
- Instances
- Method dispatch

## Design Decisions

### Tree-Walk Interpretation

jlox uses a tree-walk interpreter where the generated Abstract Syntax Tree is directly traversed during execution.

This approach keeps the implementation simple and expressive while maintaining a clear relationship between language syntax and runtime behavior.

Direct AST interpretation provides a clear execution model while keeping the relationship between syntax and runtime behavior easy to reason about.

---

### Recursive Descent Parsing

The parser uses recursive descent parsing, where grammar rules are represented through dedicated parsing functions.

This design closely mirrors the structure of the language grammar, improving readability, maintainability, and extensibility when introducing new syntax features.

---

### Abstract Syntax Tree as an Intermediate Representation

The Abstract Syntax Tree acts as a structured representation between parsing and execution.

Separating source code analysis from runtime execution allows the interpreter to handle complex language constructs while keeping individual components independent.

---

### Visitor Pattern for AST Evaluation

The interpreter uses the Visitor pattern to evaluate different AST node types.

This keeps execution logic separate from the structure of the syntax tree and allows new operations to be introduced without modifying every existing AST node.

---

### Static Variable Resolution

A dedicated resolver performs scope analysis before program execution.

Instead of determining variable scope dynamically during every lookup, the resolver calculates variable depth in advance, allowing the runtime environment to perform efficient variable access.

---

### Runtime Environment Model

Variable storage is implemented using chained environments.

Each environment maintains its own scope and references its enclosing environment, enabling lexical scoping, closures, and nested execution contexts.

## Project Structure

The project is organized into modular components, with each component responsible for a specific stage of the interpreter pipeline.

```text
jlox
│
├── src
│   └── kp
│       ├── lox
│       │   ├── Lox.java
│       │   ├── Scanner.java
│       │   ├── Parser.java
│       │   ├── Resolver.java
│       │   ├── Interpreter.java
│       │   ├── Environment.java
│       │   ├── Expr.java
│       │   ├── Stmt.java
│       │   ├── Token.java
│       │   ├── TokenType.java
│       │   ├── LoxCallable.java
│       │   ├── LoxFunction.java
│       │   ├── LoxClass.java
│       │   ├── LoxInstance.java
│       │   ├── Return.java
│       │   └── RuntimeError.java
│       │
│       └── tool
│           └── GenerateAst.java
│
├── bin
│   └── kp
│       └── lox
│           └── Compiled class files
│
└── README.md
```

### Component Overview

| Component | Responsibility |
|-----------|----------------|
| `Scanner` | Performs lexical analysis by converting source code into tokens |
| `Parser` | Converts tokens into an Abstract Syntax Tree using recursive descent parsing |
| `Expr` / `Stmt` | Defines the AST node hierarchy for expressions and statements |
| `Resolver` | Performs static analysis and resolves lexical scope information |
| `Interpreter` | Traverses the AST and executes Lox programs |
| `Environment` | Stores variables and manages nested lexical scopes |
| `LoxCallable` | Defines the interface for callable runtime objects |
| `LoxFunction` | Implements user-defined functions and closure behavior |
| `LoxClass` | Represents class definitions and class-level callable behavior |
| `LoxInstance` | Represents objects created from classes |
| `GenerateAst` | Generates AST class definitions to reduce repetitive implementation code |
| `Lox` | Provides the main entry point for running the interpreter |

## Running the Interpreter

### Requirements

- Java Development Kit (JDK) installed
- Java version 24 or compatible version

Verify your Java installation:

```bash
java -version
javac -version
```

---

### Compile the Interpreter

From the `jlox` directory, compile the source files:

```bash
javac -d bin src/kp/lox/*.java
```

This compiles the interpreter source code and places the generated class files inside the `bin` directory while preserving the package structure.

---

### Run in Interactive Mode

Launch the interpreter without providing a source file:

```bash
java -cp bin kp.lox.Lox
```

This starts the Lox REPL, allowing programs to be executed interactively.

Example:

```text
> print "Hello, Lox!";
Hello, Lox!
```

---

### Execute a Lox Program File

To execute a `.lox` source file:

```bash
java -cp bin kp.lox.Lox program.lox
```

Example:

```bash
java -cp bin kp.lox.Lox path/to/program.lox
```

## Example Programs

jlox supports a range of programming language features including variables, functions, closures, and object-oriented programming.

### Functions and Closures

```lox
fun makeCounter() {
    var count = 0;

    fun increment() {
        count = count + 1;
        print count;
    }

    return increment;
}

var counter = makeCounter();

counter();
counter();
```

Output:

```text
1
2
```

This demonstrates first-class functions and closures, where functions retain access to variables from their enclosing scope.

---

### Classes and Inheritance

```lox
class Animal {
    speak() {
        print "Some sound";
    }
}

class Dog < Animal {
    speak() {
        super.speak();
        print "Bark";
    }
}

var dog = Dog();
dog.speak();
```

Output:

```text
Some sound
Bark
```

This demonstrates classes, inheritance, method overriding, and `super` method resolution.

---

### Control Flow and Variables

```lox
var sum = 0;

for (var i = 1; i <= 5; i = i + 1) {
    sum = sum + i;
}

print sum;
```

Output:

```text
15
```

This demonstrates variables, loops, and expression evaluation.

## Future Extensions

While jlox implements the complete Lox language specification, several extensions could further improve the interpreter and runtime capabilities:

- **Additional Data Structures**
  - Support for built-in collections such as arrays and dictionaries

- **Standard Library Support**
  - Additional built-in functions for common programming tasks

- **Improved Error Reporting**
  - More detailed diagnostics with enhanced source location information

- **Performance Improvements**
  - Optimization of runtime operations and variable access patterns

- **Additional Language Features**
  - Exploration of new syntax and runtime capabilities while maintaining the existing interpreter architecture

## Acknowledgements

This project was inspired by *Crafting Interpreters* by Robert Nystrom.

The book provided valuable insights into interpreter architecture, language implementation techniques, and the design principles behind building programming language runtimes.
