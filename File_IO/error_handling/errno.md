# Proper Error Checking for System Calls: Theory and Best Practices

***

### Theory

- **System calls** interact directly with the operating system to perform tasks like file I/O, process control, memory management, etc.
- They typically indicate errors by returning a special value (e.g., `-1` or `NULL`) and **setting the global `errno` variable** to specify the error cause.
- **`errno`** is thread-local and set by system calls or library functions on error.
- Checking and handling errors properly is crucial to:
  - Detect failures early.
  - Prevent undefined behavior or data corruption.
  - Provide meaningful diagnostics.
  - Make programs robust and resilient to edge cases.
- Simply ignoring return values or not checking `errno` risks silent failures that may be hard to debug.

***

### Common Error-indicative Return Values

| Call Type              | Normal Return Values                        | Error Return                         |
|-----------------------|--------------------------------------------|------------------------------------|
| File descriptor returns| Non-negative integer (fd)                   | `-1`                              |
| Pointer-returning calls| Valid pointer                               | `NULL` (e.g., `malloc()`)          |
| Other return types     | Often zero or positive value                 | `-1` or specific error code        |

Always read the man page since some calls use different conventions.

***

### Using errno

- `errno` is set only on error **after** a system/library call indicates failure.
- It is *not cleared* by successful calls; do **not** rely on checking `errno` if the function succeeded.
- Use `perror()` or `strerror(errno)` to get human-readable error messages.
- Common practice: check return value first, then check or report `errno`.

***

### Example Code with Proper Error Handling

```c
#include <stdio.h>
#include <fcntl.h>
#include <errno.h>
#include <string.h>
#include <unistd.h>

int main() {
    int fd = open("file.txt", O_RDONLY);
    if (fd == -1) {
        // Error occurred, errno set
        fprintf(stderr, "Failed to open file.txt: %s\n", strerror(errno));
        return 1;
    }

    char buffer[128];
    ssize_t bytes_read = read(fd, buffer, sizeof(buffer));
    if (bytes_read == -1) {
        fprintf(stderr, "Read error: %s\n", strerror(errno));
        close(fd);
        return 1;
    } else if (bytes_read == 0) {
        printf("End of file reached.\n");
    } else {
        printf("Read %zd bytes.\n", bytes_read);
    }

    if (close(fd) == -1) {
        perror("close");
        return 1;
    }
    return 0;
}
```

***

### Dos & Don’ts of Error Checking

| Dos                                             | Don’ts                                              |
|------------------------------------------------|-----------------------------------------------------|
| Always check return values of system calls     | Never ignore return values assuming success         |
| Check `errno` only after an error return       | Do not check or use `errno` if call succeeded       |
| Use `perror()` or `strerror()` for messages    | Don’t print error messages without context          |
| Handle special cases like `EINTR` by retrying | Don’t crash or continue blindly after failure       |
| Document and handle expected errors properly   | Don’t assume errors won’t occur in production       |
| Close any opened file descriptors or resources | Don’t leak resources on errors                       |
| Use non-blocking calls correctly with error checks | Don’t block or deadlock waiting without error handling |

***

### Extra Tips for Robustness

- For interruptible calls (`EINTR`), retry the call unless a special condition applies.
- For partial results (e.g., `read()`, `write()`), loop until full data transfer or unrecoverable error.
- When dealing with allocation and resources, free or close on error to avoid leaks.
- Use wrapper functions that encapsulate error checking to reduce boilerplate.
- Test error paths using fault injection where possible.

***

### Wrap-up

Proper error checking with `errno` usage is a cornerstone of **robust, maintainable system programming**. Ignoring errors leads to fragile software that can fail silently or catastrophically. Always:

- Check return values.
- Use `errno` to understand and report failures.
- Handle errors gracefully.

This approach improves program correctness, debugging, and user experience.

