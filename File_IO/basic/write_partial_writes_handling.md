# Handling Partial Writes in Non-Blocking and Networked Contexts

## Theory and Explanation

- The **write() syscall** attempts to write data from a buffer to a file descriptor and returns the number of bytes actually written.
- A **partial write** happens when write() writes fewer bytes than requested. This is *common* on sockets, pipes, and in non-blocking mode.
- On **non-blocking file descriptors**, write() returns immediately without blocking. If it cannot write any data at all because buffers are full, it returns -1 and sets **errno = EAGAIN / EWOULDBLOCK**.

## Key Points
- Partial writes must be handled by **looping** on write() calls until the entire buffer is written.
- In non-blocking mode, if write() signals it would block, the program should wait (with `select()`, `poll()`, or `epoll()`) until the descriptor is writable before retrying.
- Signal interruptions cause write() to return -1 with **errno = EINTR**. The write should be retried.
- Writing to sockets or pipes is prone to partial writes due to limited kernel buffer sizes.
- Always check the return value to find out how many bytes were actually written before continuing.

***

## Practical Notes
- Use a **write buffer pointer** and **bytes remaining counter** to track writing progress.
- Avoid busy-waiting in non-blocking mode; use I/O multiplexing to efficiently wait for readiness.
- Protect against infinite loops by checking if zero bytes were written.
- For network programming, integrate this logic into event-driven architectures for scalability.

***

## Robust Write Loop: Blocking Mode Example in C

```c
#include <unistd.h>
#include <errno.h>

ssize_t write_all(int fd, const void *buf, size_t count) {
    const char *ptr = (const char *)buf;
    size_t bytes_left = count;
    while (bytes_left > 0) {
        ssize_t bytes_written = write(fd, ptr, bytes_left);
        if (bytes_written == -1) {
            if (errno == EINTR) {
                // Interrupted by signal, retry write
                continue;
            }
            // Other error
            return -1;
        }
        ptr += bytes_written;
        bytes_left -= bytes_written;
    }
    return count; // all bytes written successfully
}
```

***

## Robust Write Loop: Non-blocking Mode Example in C

```c
#include <unistd.h>
#include <errno.h>

ssize_t write_nonblocking(int fd, const void *buf, size_t count) {
    const char *ptr = (const char *)buf;
    size_t bytes_left = count;
    while (bytes_left > 0) {
        ssize_t bytes_written = write(fd, ptr, bytes_left);
        if (bytes_written == -1) {
            if (errno == EINTR) {
                // Interrupted, retry immediately
                continue;
            } else if (errno == EAGAIN || errno == EWOULDBLOCK) {
                // Would block, caller must wait for write readiness
                break;
            } else {
                // Other error
                return -1;
            }
        } else if (bytes_written == 0) {
            // No progress; stop to avoid infinite loop
            break;
        }
        ptr += bytes_written;
        bytes_left -= bytes_written;
    }
    return (count - bytes_left); // bytes actually written
}
```

***

## Summary

| Concept                   | Description                                                                                       |
|---------------------------|-------------------------------------------------------------------------------------------------|
| Partial writes            | write() can write fewer bytes than requested; caller must handle looping over remaining data.   |
| Non-blocking writes       | write() returns EAGAIN/EWOULDBLOCK if it would block; use event-driven waits before retrying.    |
| Signal interruption       | EINTR means interrupted by signal; retry write.                                                  |
| Network/socket writes     | Prone to partial writes due to limited kernel buffer sizes; track progress carefully.             |
| Robust writing strategy   | Loop on write() with updated buffer pointers and sizes, handle errors and readiness appropriately.|

***

This explanation with theory, notes, and comprehensive example code gives a complete understanding of handling partial writes in critical scenarios, supporting robust and efficient system-level I/O programming.
