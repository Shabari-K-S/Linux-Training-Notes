# Segmentation Faults and Segment Protection: Comprehensive Documentation

***

### Theory

- A **Segmentation Fault (segfault)** occurs when a program attempts to access memory incorrectly, violating the hardware-enforced memory protection rules.
- Causes include invalid pointer dereferences, buffer overflows, accessing freed memory, or writing to read-only segments.
- Modern OSes use **memory protection mechanisms** (paging and segmentation) so that each process only accesses allowed memory regions.
- The CPU detects violations via MMU checks against segment limits or page tables.
- On violation, the OS sends a **SIGSEGV** signal to the process, resulting in abnormal termination by default.
- Segmentation faults help protect memory integrity and system stability.

***

### Example Code Causing Segmentation Fault

```c
#include <stdio.h>

int main() {
    char *ptr = NULL;    // Null pointer
    *ptr = 'A';         // Invalid memory access - segfault
    return 0;
}
```

This code attempts to write through a null pointer, causing a segmentation fault.

***

### Dos and Don’ts

| Dos                                          | Don’ts                                   |
|----------------------------------------------|-----------------------------------------|
| Initialize pointers before use                | Don’t dereference null or uninitialized pointers |
| Check memory allocation success (malloc/calloc) | Don’t ignore return values from allocators |
| Validate array boundaries and buffer sizes   | Avoid writing beyond allocated regions  |
| Use modern safe string functions (`strncpy`) | Don’t use unsafe functions like `gets()` or `strcpy()` without safeguards |
| Use debugging tools (gdb, Valgrind)           | Don’t ignore warnings and unreachable code paths |
| Handle SIGSEGV gracefully if needed           | Don’t mask or suppress segmentation fault signals carelessly |

***

### Summary Table

| Topic            | Description                                                                                  |
|------------------|----------------------------------------------------------------------------------------------|
| Segmentation fault | Hardware exception from invalid memory access                                              |
| Segment protection | Memory region enforcement by hardware/MMU                                                 |
| SIGSEGV          | Signal sent by OS on segmentation fault                                                     |
| Prevention       | Proper pointer management, bounds checking, safe APIs                                        |
| Debugging        | Use gdb, core dumps, sanitizers, and Valgrind for locating and fixing segfault causes        |

***

This documentation provides a solid foundation for developers and system programmers to understand, diagnose, and prevent segmentation faults, along with best coding practices and robust handling.
