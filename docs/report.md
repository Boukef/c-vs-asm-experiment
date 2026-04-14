# Comparative Analysis of C vs Assembly: “Hello World” Program on Linux (x86-64)

## 1. Objective

The purpose of this experiment is to analyze the differences between:

* A program written in the C programming language
* A program written in pure x86-64 assembly

The comparison focuses on:

* Binary size
* Generated assembly output
* Abstraction overhead
* Execution model

---

## 2. Environment

* Operating System: Ubuntu Linux (x86-64)
* Compiler: GCC 13.3.0
* Assembler: NASM
* Linker: GNU ld
* Architecture: x86-64

---

## 3. Methodology

Three implementations of a “Hello World” program were created:

### 3.1 C Program using Standard Library

```c
#include <stdio.h>

int main() {
    printf("Hello, World!\n");
    return 0;
}
```

Compiled using:

```bash
gcc hello.c -o hello_c
```

---

### 3.2 Generated Assembly from C

Command used:

```bash
gcc -S hello.c -o hello_generated.s
```

Key observations from generated assembly:

* Function prologue and epilogue:

  * `pushq %rbp`, `movq %rsp, %rbp`, `popq %rbp`
* Call to external function:

  * `call puts@PLT`
* Use of `.rodata` section for string storage
* Presence of metadata and alignment directives

---

### 3.3 Pure Assembly Program (NASM)

```asm
section .data
    message db "Hello, World!", 10
    length equ $ - message

section .text
    global _start

_start:
    mov rax, 1
    mov rdi, 1
    mov rsi, message
    mov rdx, length
    syscall

    mov rax, 60
    xor rdi, rdi
    syscall
```

Compiled using:

```bash
nasm -f elf64 hello.asm -o hello.o
ld hello.o -o hello_asm
```

---

### 3.4 C Program Using System Call

```c
#include <unistd.h>

int main() {
    write(1, "Hello, World!\n", 14);
    return 0;
}
```

Compiled using:

```bash
gcc hello_syscall.c -o hello_syscall
```

---

## 4. Results

| Program Type      | Binary Size | Stripped Size |
| ----------------- | ----------- | ------------- |
| Assembly          | 8.7 KB      | 8.3 KB        |
| C (printf)        | 16 KB       | 15 KB         |
| C (write syscall) | 16 KB       | ~16 KB        |

---

## 5. Analysis

### 5.1 Why Assembly is Smaller

The assembly program:

* Uses direct Linux system calls (`write`, `exit`)
* Does not depend on external libraries
* Has a minimal entry point (`_start`)
* Avoids runtime initialization

---

### 5.2 Why C Produces Larger Binaries

Even for simple programs, C introduces:

#### a) Runtime Startup Code

* Provided by the C runtime (CRT)
* Sets up stack, environment, and calls `main`

#### b) Standard Library Usage

* `printf` expands into multiple internal function calls
* Uses buffering and formatting logic

#### c) Linking Overhead

* Dynamic linking via Procedure Linkage Table (PLT)
* Global Offset Table (GOT)

---

### 5.3 Generated Assembly Complexity

The generated `.s` file includes:

* Function call abstraction (`puts`)
* Stack frame management
* Compiler-inserted metadata (e.g., `.cfi`, `.ident`)

These are required for:

* Debugging
* ABI compliance
* Compatibility with the OS

---

### 5.4 Why C (write) is Still Large

Despite using `write`, the binary remains large because:

* It still links against the C runtime
* Uses `main` instead of `_start`
* Includes standard initialization code

---

## 6. Key Insights

### Insight 1: Abstraction Overhead

Higher-level languages introduce overhead due to:

* Libraries
* Runtime initialization
* Portability layers

---

### Insight 2: Assembly Provides Full Control

Assembly allows:

* Direct system call usage
* Minimal binary size
* Precise control over execution

However:

* It sacrifices portability and maintainability

---

### Insight 3: Libraries, Not C Itself, Add Size

The main contributor to size is:

* The standard library (e.g., `printf`)
* Runtime support code

---

### Insight 4: Trade-off Between Efficiency and Productivity

| Factor      | Assembly | C        |
| ----------- | -------- | -------- |
| Binary Size | Small    | Larger   |
| Control     | Full     | Partial  |
| Complexity  | High     | Moderate |
| Portability | Low      | High     |

---

## 7. Conclusion

This experiment demonstrates that:

* Assembly produces smaller and more direct executables
* C introduces abstraction layers that increase binary size
* The majority of overhead in C programs comes from runtime and libraries, not the language itself

While assembly is optimal for minimal and performance-critical tasks, C provides a practical balance between control and development efficiency.

---

## 8. Future Work

Possible extensions of this experiment:

* Compile C without standard library (`-nostdlib`)
* Static vs dynamic linking comparison
* Analyze binaries using `objdump` and `readelf`
* Build a minimal program using only `_start` in C

---
