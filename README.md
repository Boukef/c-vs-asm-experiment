# C vs Assembly Experiment

This project compares a simple "Hello World" program written in:

- C (using printf)
- C (using syscall)
- Pure x86-64 Assembly

## Structure

- `src/` → Source code
- `build/` → Compiled binaries and generated assembly
- `docs/` → Detailed report

## How to Build

### C version
```
gcc src/hello.c -o build/hello_c
```

### C syscall version
```
gcc src/hello_syscall.c -o build/hello_syscall
```

### Assembly version
```
nasm -f elf64 src/hello.asm -o build/hello.o
ld build/hello.o -o build/hello_asm
```

## Goal

To understand:
- Abstraction overhead
- Binary size differences
- Low-level execution behavior
