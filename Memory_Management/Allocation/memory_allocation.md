# Memory Allocation in C

Memory allocation is essential for dynamic memory management in C, allowing programs to request memory during execution rather than at compile time.

#### 1. `malloc`

- **Functionality:** Allocates a specified number of bytes of uninitialized memory on the heap.
- **Prototype:** `void *malloc(size_t size);`
- **Behavior:** Returns a pointer to the allocated memory block or `NULL` if the allocation fails.
- **Memory state:** The allocated memory contains garbage values (uninitialized).
- **Usage Example:**
  ```c
  int *arr = (int *)malloc(10 * sizeof(int));
  ```

#### 2. `calloc`

- **Functionality:** Allocates memory for an array of elements and initializes all bits to zero.
- **Prototype:** `void *calloc(size_t num, size_t size);`
- **Behavior:** Returns a pointer to the allocated, zero-initialized memory block or `NULL` on failure.
- **Memory state:** All bytes zeroed.
- **Usage Example:**
  ```c
  int *arr = (int *)calloc(10, sizeof(int));
  ```

#### 3. `realloc`

- **Functionality:** Changes the size of a previously allocated memory block.
- **Prototype:** `void *realloc(void *ptr, size_t new_size);`
- **Behavior:** Returns a pointer to the resized memory block. Content is preserved up to the smaller of the old and new sizes. If it cannot resize in place, a new block is allocated, and old data is copied.
- **Usage Example:**
  ```c
  arr = (int *)realloc(arr, 20 * sizeof(int));
  ```

#### 4. `alloca`

- **Functionality:** Allocates memory on the **stack** dynamically.
- **Prototype:** `void *alloca(size_t size);`
- **Behavior:** Memory is automatically freed when the function that called `alloca` returns. Faster than `malloc` but limited by stack size.
- **Usage:** Useful for temporary memory with automatic cleanup.
- **Caution:** Use carefully to avoid stack overflow.
- **Example:**
  ```c
  char *buffer = (char *)alloca(256);
  ```

#### 5. `free`

- **Functionality:** Frees memory allocated by `malloc`, `calloc`, or `realloc`.
- **Prototype:** `void free(void *ptr);`
- **Behavior:** Returns the allocated memory back to the system for reuse. Passing `NULL` to `free()` is safe and has no effect.
- **Usage Example:**
  ```c
  free(arr);
  ```

#### 6. `brk` and `sbrk`

- **Overview:** Low-level system calls to control the end of the data segment (heap) for a process.
- **`brk(void *addr)`**
  - Sets the end of the data segment to the specified address.
- **`sbrk(intptr_t increment)`**
  - Increments (or decrements) the heap size by `increment` bytes.
  - Returns the previous end of data segment on success.
- **Usage:** Used internally by the standard memory allocators like `malloc`. Generally, not used directly in application code.
- **Caution:** These calls operate at a lower level and require careful use to avoid memory corruption.

***

### Summary Table

| Function/Call | Purpose                          | Memory Region    | Initialization     | Notes                          |
|---------------|--------------------------------|------------------|--------------------|--------------------------------|
| `malloc`      | Allocate memory                 | Heap             | Uninitialized      | Returns `NULL` on failure      |
| `calloc`      | Allocate zero-initialized memory| Heap            | Zeroed             | Useful for arrays              |
| `realloc`     | Resize allocated memory        | Heap             | Preserves content  | Can move block if needed       |
| `alloca`      | Allocate memory on stack       | Stack            | Uninitialized      | Auto freed on function exit    |
| `free`        | Free allocated memory          | Heap             | N/A                | Must be called to avoid leaks  |
| `brk`         | Set end of data segment        | Heap             | N/A                | Low-level system call          |
| `sbrk`        | Increase/decrease data segment | Heap             | N/A                | System call, incremental change|

***

### Important Notes

- Memory allocated dynamically must be freed explicitly using `free()` to avoid memory leaks.
- Stack allocation (`alloca`) is simple and fast but limited by stack size and scope.
- `malloc`, `calloc`, and `realloc` are standard ways to manage dynamic heap memory.
- `brk` and `sbrk` interact with the heap area but are normally abstracted away by higher-level allocators.
- Always check the return value of allocation functions for `NULL` to handle allocation failures gracefully.

These notes provide a concise understanding of dynamic memory allocation mechanisms and their functions in C.

--- 

## Program break 

A **program break** is the current end address of the process's data segment (heap area) in memory where dynamic memory allocation occurs.

### Detailed Explanation

- The program break marks the boundary between allocated memory (heap) and unallocated memory in a process's address space.
- When a process requests more heap memory (e.g., via `malloc()`), the system can **increase the program break** to allocate more space.
- Conversely, reducing the program break releases memory back to the system.
- This adjustment is managed via the **`brk()` and `sbrk()`** system calls:
  - `brk(void *addr)` sets the program break to a given address.
  - `sbrk(intptr_t increment)` moves the program break by a certain number of bytes relative to its current position.
- Initially, the program break is set just after the uninitialized data segment (`.bss`) of the program.
- The heap grows upward from this initial break as more memory is allocated.

### Importance in Memory Management

- The program break controls the size of the heap where `malloc()`, `calloc()`, `realloc()` allocate dynamic memory.
- Increasing the program break expands heap space for allocations.
- Decreasing it releases memory, but excessive shrinking can be limited by allocator implementations.
- Modern allocators might also use `mmap()` alongside `brk()`/`sbrk()` for memory management.

### Summary

| Term            | Definition                                                   |
|-----------------|--------------------------------------------------------------|
| Program break   | The end address of the data segment (heap) of a process      |
| `brk()`         | System call to set the program break to a specific address   |
| `sbrk()`        | System call to increment/decrement the program break         |
| Role            | Controls heap size for dynamic memory allocation             |

This concept is foundational in understanding how low-level memory allocation works in Unix-like operating systems.
