# C and Shell Exercises

A structured collection of introductory and intermediate exercises in **C** and **Unix shell scripting**.

## Contents

- `C.00`–`C.08`: exercises covering fundamental C programming, functions, pointers, strings, arrays, recursion, command-line arguments, dynamic allocation, and header files.
- `Shell.00`–`Shell.01`: shell exercises involving command-line utilities, file operations, permissions, environment information, and small scripts.
- `bibliotecas/`: supporting C library implementations used by some exercises.

Each exercise is kept in its own directory to make the progression and original task boundaries visible.

## Working with the exercises

Most C exercises are standalone source files. Compile an individual exercise with a C compiler, for example:

```bash
cc -Wall -Wextra -Werror path/to/file.c -o exercise
./exercise
```

Shell scripts can be inspected and run with the appropriate shell:

```bash
bash path/to/script.sh
```

Some exercises require a specific function signature or output format, so check the corresponding source and assignment requirements before compiling or running them.

## Notes

This repository is a learning archive, not one single application. It contains exercise artefacts and examples; individual folders may have different build or execution requirements.
