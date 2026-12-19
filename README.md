XlynEngine

A Lightweight C-Based Command-Line Engine

XlynEngine is a C-based command-line project featuring a custom interactive shell and an integrated calculator. It is designed to provide a simple terminal environment with built-in commands and mathematical operations.

Features

- Custom interactive command-line shell.
- Integrated calculator.
- Basic arithmetic operations.
- Mathematical functions.
- File management commands.
- Lightweight C implementation.
- Modular source-code structure.

Project Structure

XlynEngine/
│
├── main.c
├── shell.c
├── shell.h
├── calc.c
├── calc.h
├── README.md
└── LICENSE

Note: The file structure may vary depending on the current version.

Available Commands

Command| Description
"help--"| Displays help information
"ver--"| Displays version information
"calc--"| Opens the calculator
"fcreate--"| File creation
"fdelete--"| File deletion
"exit--"| Exits the shell

Calculator Operations

- Addition
- Subtraction
- Multiplication
- Division
- Square Root
- Cube Root
- Square
- Cube
- Power
- Remainder

Requirements

- C compiler (GCC or Clang)
- Terminal or command-line environment

Build

Compile the source files:

clang main.c shell.c calc.c -o XlynEngine -lm

Run

./XlynEngine

Technology

- Language: C
- Compiler: Clang / GCC
- Platform: Command-line environments

Documentation

Detailed project documentation is available in:

"docs/XlynEngineDocs.pdf"

Project Status

XlynEngine is an actively developed project. Features and functionality may evolve as development continues.

License

This project is licensed under the MIT License. See the "LICENSE" file for details.

---

Developed by PRINCE-DEV80
