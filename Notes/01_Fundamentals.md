# Fundamentals

## Overview

Every C program starts execution from the `main()` function, which serves as the entry point of the program. This chapter introduces the basic structure of a C program, its compilation stages, and the purpose of each program component.

---

## First C Program

```c
#include <stdio.h>

int main()
{
    printf("Jay Ganesh...\n");

    return 0;
}
```

### Output

```text
Jay Ganesh...
```

---

## Compilation Commands

### Generate Preprocessed File

```bash
gcc -E Demo.c -o Demo.i
```

### Generate Assembly File

```bash
gcc -S Demo.c -o Demo.s
```

### Generate Object File

```bash
gcc -c Demo.c -o Demo.o
```

### Generate Executable File

```bash
gcc Demo.c -o Demo
```

### Run the Program

**Windows**

```bash
Demo.exe
```

**Linux / macOS**

```bash
./Demo
```

---

## Program Components

| Component | Description |
| :-------- | :---------- |
| `#`        | Indicates a preprocessor directive. |
| `#include` | Includes the specified header file before compilation. |
| `<stdio.h>` | Standard Input/Output header that provides functions such as `printf()` and `scanf()`. |
| `int` | Specifies that the `main()` function returns an integer value. |
| `main()` | Entry point of every C program. Program execution begins here. |
| `{ }` | Defines a block of code and determines its scope. |
| `printf()` | Displays formatted output to the standard output stream (`stdout`), which is typically the console. |
| `" "` | Represents a string literal. |
| `\n` | Escape sequence that moves the cursor to the next line. |
| `;` | Marks the end of an executable statement. |
| `return` | Terminates the current function and returns control to the caller. |
| `return 0;` | Indicates successful program termination. |

---

## Program Structure

```text
Preprocessor Directives
        │
        ▼
main() Function
        │
        ▼
Program Statements
        │
        ▼
return 0;
```

---

## Important Points

- Every C program begins execution from the `main()` function.
- Include the required header files before using library functions.
- `stdio.h` provides standard input and output functions.
- `printf()` is used to display formatted output.
- Every executable statement in C must end with a semicolon (`;`).
- Curly braces (`{ }`) define the scope of a block.
- The preprocessor executes before the compiler.
- `return 0;` indicates successful program termination.

---

## Quick Revision

- `#` → Preprocessor directive
- `#include` → Includes a header file
- `stdio.h` → Standard Input/Output header
- `int` → Return type of `main()`
- `main()` → Entry point of the program
- `{ }` → Defines a block (scope)
- `printf()` → Displays formatted output
- `" "` → String literal
- `\n` → Newline escape sequence
- `;` → Statement terminator
- `return` → Returns control to the caller
- `return 0;` → Indicates successful program termination