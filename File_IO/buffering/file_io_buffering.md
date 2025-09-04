# File IO Buffering

**File I/O buffering** in C is a mechanism where the C library temporarily stores input or output data in a memory "buffer" before actually performing the read or write operation on the file. This improves program efficiency by reducing the number of slow system calls and allowing data to be handled in larger, more efficient chunks.[1][5][6]

***

## How Buffering Works

- **When Writing:** Data goes into the buffer first. It is physically written to the file only when the buffer is full, when a newline is output (in line-buffered mode), when flushed, or when the file is closed.
- **When Reading:** Data is read from the file into the buffer in big chunks. Program reads then get data from the buffer, not directly from disk, reducing I/O overhead.[5][6]

***

## Types of Buffering

| Type            | Description                                                                 |
|-----------------|-----------------------------------------------------------------------------|
| Fully Buffered  | Transfers data when the buffer is full. Good for most files.                |
| Line Buffered   | Transfers data when a newline is encountered or buffer is full.              |
| Unbuffered      | Transfers data immediately (no buffering). Useful for special files/devices. |

- Functions like `setvbuf()` and `setbuf()` allow you to change buffering modes and buffer size.[6][5]
- By default: Terminal streams are line-buffered, files are fully buffered, and some special streams may be unbuffered.

***

## Example: Setting Buffering in C

```c
#include <stdio.h>

int main() {
    FILE *file = fopen("example.txt", "w");
    char buffer;

    // Set the file stream to be fully buffered with a custom buffer
    setvbuf(file, buffer, _IOFBF, sizeof(buffer));

    fprintf(file, "Hello, buffered world!\n");
    // Buffer will actually be written to disk only when full or when:
    fflush(file); // You manually flush it

    fclose(file);
    return 0;
}
```
- This program sets a 1024-byte buffer for file output and writes data using that buffer.[1][5]

***

## Why Use Buffering?

- **Efficiency**: Minimizes costly disk operations.[5]
- **Performance**: Reading/writing large chunks is faster than byte-by-byte or char-by-char.

***

## Buffer Cache 

In simple terms, a **buffer cache** is a part of a computer's memory where the operating system temporarily stores data that is being transferred between the computer and the disk storage (like hard drives or SSDs).

***

### What does buffer cache do?

- It **holds data read from or written to the disk**, so the computer doesn’t have to access the slower disk every time the data is needed.
- Think of it as a **middleman** or a temporary waiting area in fast memory (RAM) to speed up the input/output (I/O) operations.
- When a program needs to read data, the system first checks the buffer cache; if the data is there (a *cache hit*), it can be read quickly without going to disk.
- For writes, data is first written to this cache and later flushed to the disk, improving performance by grouping several writes together.

***

### Why is buffer cache important?

- It drastically **improves system performance** by reducing slow disk accesses.
- It takes advantage of the principle that programs often access the same data repeatedly (locality of reference).
- Helps in efficient management of reads and writes, blending fast memory speed with slower disk access.[1][4]

***

### Simple analogy

If the computer is like a library, the buffer cache is like a small desk where frequently used books are kept temporarily so the librarian doesn’t have to go back and forth to the large shelves (disk) every time.

