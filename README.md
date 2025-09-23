# Compiler for miniC

This repository contains a compiler designed from scratch for a reduced version of the C programming language, referred to as **miniC**.

## Overview

- **miniC** is a simplified subset of the C language, created for educational purposes and to demonstrate the principles of compiler construction.
- The compiler is implemented primarily using **Yacc** (Yet Another Compiler Compiler) for parsing, and **Lex** for lexical analysis.
- The build process is managed using a **Makefile**.

## Features

- **Lexical Analysis:** Tokenizes the input miniC code using Lex.
- **Parsing:** Analyzes the syntax of the tokenized input using Yacc.
- **Syntax Checking:** Reports errors for invalid syntax according to the miniC grammar.
- **Intermediate Code Generation:** Produces an intermediate representation of the code (if implemented).
- **Simple Error Reporting:** Helps users identify and fix issues in their miniC code.

## Requirements

- Lex (flex)
- Yacc (bison)
- GCC (for compiling the generated C code)
