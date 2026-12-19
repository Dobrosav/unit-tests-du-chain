# Unit Tests & Dependency Chain Analysis

A **Java project** for unit testing and dependency chain analysis, featuring helper utilities, a simulator, symbol table implementation, and testing modules. Designed for educational purposes in software testing and static analysis.

## Features

- **Unit Testing Framework**: Custom testing utilities and helpers
- **Dependency Chain Analysis**: Symbol table and dependency tracking
- **Simulator**: Execution simulation for testing scenarios
- **Modular Architecture**: Separated concerns (helpers, simulator, symtable, testing)
- **Eclipse Project**: Pre-configured for Eclipse IDE (`.classpath`, `.project`)

## Tech Stack

- **Language**: Java (JDK 8+)
- **Build System**: Eclipse Ant-based (`.classpath`, `.project`)
- **Testing**: Custom testing module (pre-JUnit / educational)
- **IDE**: Eclipse IDE (recommended)

## Project Structure

```
unit-tests-du-chain/
├── src/
│   ├── helpers/                      # Utility classes
│   ├── simulator/                    # Execution simulator
│   ├── symtable/                     # Symbol table implementation
│   └── testing/                      # Testing utilities & test cases
├── bin/                              # Compiled output (generated)
├── .classpath                        # Eclipse classpath config
├── .project                          # Eclipse project config
├── .settings/                        # Eclipse preferences
└── README.md
```

## Modules

### `helpers/`
Common utilities used across the project:
- String manipulation
- Collection helpers
- I/O utilities
- Logging/debugging aids

### `simulator/`
Execution simulation engine:
- Program state representation
- Step-by-step execution
- Variable tracking
- Control flow simulation

### `symtable/`
Symbol table implementation for dependency analysis:
- Symbol insertion, lookup, removal
- Scope management (nested scopes)
- Type information storage
- Dependency graph construction
- Cross-reference generation

### `testing/`
Testing infrastructure:
- Test case definitions
- Assertion helpers
- Test runner
- Result reporting

## Prerequisites

- **Java JDK 8+**
- **Eclipse IDE** (recommended) or any Java IDE

## Setup

### Eclipse (Recommended)

1. `File > Import > General > Existing Projects into Workspace`
2. Select `unit-tests-du-chain` directory
3. Project compiles automatically (Build Automatically)

### Other IDEs (IntelliJ, VS Code)

1. Import as Java project
2. Set `src/` as source root
3. Set `bin/` as output directory
4. Ensure JDK 8+ configured

### Command Line

```bash
# Compile
mkdir -p bin
javac -d bin -sourcepath src src/helpers/*.java src/simulator/*.java src/symtable/*.java src/testing/*.java

# Run (adjust main class as needed)
java -cp bin testing.TestRunner
```

## Key Concepts

### Dependency Chain Analysis

The `symtable/` module builds a **symbol table** that tracks:
- Variable declarations and types
- Method signatures
- Class/interface hierarchies
- **Dependencies** between symbols (uses, extends, implements)

This enables:
- Impact analysis (what breaks if X changes?)
- Dead code detection
- Circular dependency detection
- Refactoring safety checks

### Simulator

The `simulator/` module provides a **lightweight execution model** for:
- Testing control flow paths
- Verifying variable states at checkpoints
- Simulating exception scenarios
- Generating test coverage data

## Academic Context

This project appears to be **coursework** for:
- **Software Testing** / **Quality Assurance**
- **Static Analysis** / **Compiler Construction**
- **Program Analysis** techniques

Likely from **University of Belgrade, Faculty of Electrical Engineering (ETF)** based on project naming conventions.

## Extending

### Adding New Test Cases

1. Create class in `src/testing/`
2. Extend base test class (if exists)
3. Implement test methods using helpers
4. Register in test runner

### Enhancing Symbol Table

1. Add new symbol types in `symtable/`
2. Update dependency graph logic
3. Extend query API for new analyses

## License

Educational / Academic project.

---

*Unit testing utilities with dependency chain analysis for software quality coursework.*