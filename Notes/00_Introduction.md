# Introduction

## Overview

C is a general-purpose, compiled, procedural programming language widely used for system programming, embedded systems, operating systems, and performance-critical applications.

Before learning C programming, it is essential to understand how a computer executes a program. Every C program passes through multiple stages, from writing the source code to executing machine instructions on the CPU.

---

## Programming Languages

A programming language is a medium used to communicate with a computer by writing instructions to solve a problem.

### Types of Programming Languages
___________________________________________
| Level        | Examples                 |
|--------------|--------------------------|
| High-Level   | C, C++, Java, Python     |
| Middle-Level | Assembly Language        |
| Low-Level    | Machine Language (Binary)|
|_________________________________________|
---

## Program vs Process

### Program

A **Program** is a collection of instructions stored on secondary storage. It is a passive entity that does not execute until it is loaded into memory.

### Process

A **Process** is a running instance of a program. Once a program is loaded into RAM and begins execution, it becomes a process.

---

## Toolchain

A **Toolchain** is a collection of software tools that converts human-readable source code into an executable machine code program.

### Toolchain Flow

```text
Editor (.c)
    │
    ▼
Preprocessor (.i)
    │
    ▼
Compiler (.s / .asm)
    │
    ▼
Assembler (.o / .obj)
    │
    ▼
Linker (.exe)
    │
    ▼
Loader
    │
    ▼
RAM
    │
    ▼
CPU Execution
```

### Components

- **Editor** – Used to write and edit source code.
- **Preprocessor** – Processes preprocessor directives such as `#include` and `#define`.
- **Compiler** – Converts high-level source code into assembly language.
- **Assembler** – Converts assembly language into object code.
- **Linker** – Combines object files and required libraries to generate an executable file.
- **Loader** – Loads the executable program from secondary storage into RAM before execution.

---

## Operating System

An **Operating System (OS)** is system software that acts as an interface between the user, application software, and computer hardware.

### Responsibilities

- File Management
- Memory Management
- Process Management
- CPU Scheduling
- Hardware Abstraction

**Examples:** Windows, Linux, macOS

---

## Computer Components

A computer system mainly consists of:

- CPU (Central Processing Unit)
- RAM (Random Access Memory)
- ROM (Read Only Memory)
- Secondary Storage (HDD / SSD)
- Input Devices
- Output Devices
- Motherboard
- System Bus

---

## CPU (Central Processing Unit)

The **Central Processing Unit (CPU)** executes machine instructions and controls the overall operation of the computer.

### Main Components

#### Arithmetic Logic Unit (ALU)

Performs arithmetic and logical operations such as:

- Addition
- Subtraction
- Multiplication
- Division
- Logical Operations (AND, OR, NOT)
- Comparison

#### Control Unit (CU)

Controls the execution of instructions and coordinates communication between the CPU, memory, and input/output devices.

#### Registers

Registers are high-speed memory locations inside the CPU used to store instructions, memory addresses, and intermediate results during execution.

#### Floating Point Unit (FPU)

A specialized processing unit responsible for floating-point and mathematical calculations.

---

## Memory

### RAM (Random Access Memory)

RAM is the primary memory used during program execution.

#### Characteristics

- Volatile memory
- Directly accessed by the CPU
- Stores running programs
- Stores program instructions, variables, stack, and heap during execution

### ROM (Read Only Memory)

ROM is non-volatile memory that stores firmware (BIOS/UEFI), which is required to boot the computer.

### Secondary Storage

Secondary storage is used for permanent data storage.

**Examples**

- HDD (Hard Disk Drive)
- SSD (Solid State Drive)
- CD/DVD

Programs and data are stored permanently in secondary storage and are loaded into RAM before execution.

---

## Input and Output Devices

### Input Devices

Input devices are used to provide data to the computer.

**Examples**

- Keyboard
- Mouse

The keyboard acts as the default **Standard Input (`stdin`)** device in C programming.

### Output Devices

Output devices are used to display processing results.

**Examples**

- Monitor
- Console
- Printer

The console acts as the default **Standard Output (`stdout`)** device in C programming.

---

## Motherboard

The motherboard is the main circuit board that connects and enables communication between all hardware components.

It connects:

- CPU
- RAM
- ROM
- Storage Devices
- Input Devices
- Output Devices

---

## System Bus

A **Bus** is a communication pathway that transfers information between different hardware components.

### Types of Buses

#### Data Bus

Transfers data between the CPU, memory, and input/output devices.(bidirectional)

#### Address Bus

Transfers memory addresses from the CPU to memory.(Unidirectional)

#### Control Bus

Transfers control signals such as:

- Read
- Write
- Interrupt
- Clock

---

## Program Execution Flow

```text
Write Source Code (.c)
        │
        ▼
Compile & Build
        │
        ▼
Generate Executable (.exe)
        │
        ▼
Load into RAM
        │
        ▼
CPU Fetches Instructions
        │
        ▼
Decode Instructions
        │
        ▼
Execute Instructions
        │
        ▼
Store Results
```

---

## Local Environment Setup

### Editor

- Visual Studio Code

### Compiler Toolchain

- MinGW (GCC)

---

## Why Learn Computer Architecture?

Understanding computer architecture helps programmers:

- Understand how programs execute
- Improve code efficiency
- Optimize memory usage
- Debug runtime issues
- Build a strong foundation for Operating Systems, Data Structures, Embedded Systems, and System Programming

---

## Quick Revision

- C is a compiled, procedural programming language.
- A Program is a passive entity stored on secondary storage.
- A Process is a running instance of a program in RAM.
- The CPU executes only machine language (binary) instructions.
- Every C program passes through the Toolchain before execution.
- RAM is volatile memory used during program execution.
- ROM stores firmware required to boot the computer.
- The Operating System manages memory, processes, files, and hardware resources.
- The CPU follows the **Fetch → Decode → Execute** cycle to execute every instruction.