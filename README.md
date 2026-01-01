# C Compiler - Lexical and Syntax Analyzer

A compiler implementation for a C-like language built using Flex (lexical analyzer) and Bison (parser). This project performs lexical analysis, syntax analysis, semantic analysis, and generates a parse tree for C programs.

## Project Overview

This compiler project implements a complete front-end compiler that includes:
- **Lexical Analysis** - Tokenizes source code and identifies lexical errors
- **Syntax Analysis** - Parses tokens according to C grammar rules
- **Semantic Analysis** - Type checking, scope management, and error detection
- **Symbol Table Management** - Hash-based symbol table with scope tracking
- **Parse Tree Generation** - Builds and outputs the complete parse tree

## Features

### Lexical Analyzer (`2005118.l`)
- **Token Recognition**: Identifies keywords, identifiers, constants, operators, and delimiters
- **String Processing**: Handles single-line and multi-line strings with escape sequences
- **Character Literals**: Processes character constants with escape sequences
- **Comment Handling**: Supports single-line (`//`) and multi-line (`/* */`) comments
- **Error Detection**:
  - Unfinished strings and characters
  - Invalid identifiers
  - Ill-formed numbers
  - Unrecognized characters
  - Multiple decimal points

### Parser (`2005118.y`)
- **Grammar Rules**: Implements C language grammar including:
  - Variable declarations (simple and array)
  - Function declarations and definitions
  - Control structures (if-else, for, while, do-while)
  - Expressions (arithmetic, logical, relational)
  - Compound statements with scope management
  
- **Semantic Checks**:
  - Type compatibility checking
  - Void type usage validation
  - Array indexing validation
  - Function parameter matching
  - Undeclared variable detection
  - Redeclaration errors
  - Division by zero warnings
  
- **Error Recovery**: Handles syntax errors with error productions

### Symbol Table (`2005118_symboltable.h`)
- **Hash-Based Implementation**: Uses SDBM hash function
- **Scope Management**: Hierarchical scope table with parent-child relationships
- **Symbol Information**: Stores:
  - Name and type
  - Type specifier (INT, FLOAT, VOID, CHAR)
  - Function information (parameters, declaration/definition status)
  - Array size
  - Line number information
  
- **Operations**:
  - Insert, lookup, and delete symbols
  - Scope enter/exit
  - Symbol table printing

## File Structure

```
compiler/
├── 2005118_symboltable.h    # Symbol table implementation
├── 2005118.l                # Flex lexical analyzer
└── 2005118.y                # Bison parser
```

## Building the Compiler

### Prerequisites
- Flex (Fast Lexical Analyzer)
- Bison (GNU Parser Generator)
- GCC/G++ Compiler

### Compilation Steps

```bash
# Generate parser
bison -d -y 2005118.y

# Generate lexer
flex 2005118.l

# Compile and link
g++ -w -c y.tab.c
g++ -w lex.yy.c y.tab.o -lfl -o compiler

# Or use a single command
g++ -w lex.yy.c y.tab.c -lfl -o compiler
```

## Usage

```bash
./compiler input.c
```

### Output Files
The compiler generates three output files:

1. **`log.txt`**: Detailed log of tokens, grammar rules, and symbol tables
2. **`parse.txt`**: Parse tree representation with line numbers
3. **`error.txt`**: All semantic and type errors detected

## Supported Language Features

### Data Types
- `int`
- `float`
- `void`
- `char`
- `double`

### Operators
- **Arithmetic**: `+`, `-`, `*`, `/`, `%`
- **Relational**: `<`, `<=`, `>`, `>=`, `==`, `!=`
- **Logical**: `&&`, `||`, `!`
- **Bitwise**: `&`, `|`, `^`, `<<`, `>>`
- **Assignment**: `=`
- **Increment/Decrement**: `++`, `--`

### Control Structures
- `if`, `if-else`
- `for` loop
- `while` loop
- `do-while` loop
- `switch-case`
- `return`

### Special Features
- `println()` - Output function
- Arrays with integer indexing
- Function declarations and definitions with parameters

## Error Detection

The compiler detects various errors including:

### Lexical Errors
- Unfinished strings and character constants
- Invalid identifiers (digits followed by letters)
- Ill-formed numbers
- Too many decimal points
- Unfinished comments

### Semantic Errors
- Undeclared variables/functions
- Redeclaration of variables/parameters
- Type mismatches in assignments and operations
- Void type used in expressions
- Array indexing with non-integer
- Function parameter count/type mismatches
- Division/modulus by zero
- Data loss in type conversions

## Example

### Input Code (`input.c`)
```c
int main() {
    int x, y;
    float z;
    x = 5;
    y = 10;
    z = x + y;
    println(z);
    return 0;
}
```

### Running
```bash
./compiler input.c
```

### Output
- **log.txt**: Token stream and symbol tables
- **parse.txt**: Parse tree structure
- **error.txt**: Any errors/warnings detected

## Implementation Details

### Hash Function
Uses SDBM hash algorithm for efficient symbol lookup:
```cpp
hash = (unsigned long long)c + (hash << 6) + (hash << 16) - hash
```

### Scope Management
- Hierarchical scope tables with unique IDs (e.g., "1", "1.1", "1.2")
- Automatic scope creation for compound statements
- Function parameters inserted into function scope

### Parse Tree
- Each node contains:
  - Grammar rule name
  - Type and name
  - Line number range
  - Child nodes (parse list)
  
## Limitations
- Does not generate intermediate code or assembly
- Limited to basic C features
- No preprocessor support
- No struct/union support

## Author
Student ID: 2005118

## License
Educational project - free to use and modify for learning purposes.
