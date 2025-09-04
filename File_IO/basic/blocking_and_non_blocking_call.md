# Blocking and Non-Blocking call

A **blocking call** in C is a function that waits (blocks execution) until an operation completes before returning, preventing the program from continuing until the task finishes. A **non-blocking call**, in contrast, returns immediately if the operation cannot be performed, allowing the program to keep running other code without waiting.[1][6]

***

## Blocking Example

For file reads, the standard `read()` call is blocking by default:

```c
#include <stdio.h>
#include <unistd.h>
#include <fcntl.h>

int main() {
    int fd = open("myfile.txt", O_RDONLY);
    if (fd == -1) { perror("open"); return 1; }

    char buf;
    // BLOCKING: waits here until there is data to be read
    ssize_t n = read(fd, buf, 100);
    if (n > 0) {
        buf[n] = '\0';
        printf("Read: %s\n", buf);
    }
    close(fd);
    return 0;
}
```
*If there is no data (e.g. on a pipe or socket), this call can block indefinitely until data becomes available.*[5][1]

***

## Non-Blocking Example

To make reading from a pipe non-blocking, set the file descriptor using `fcntl()` and `O_NONBLOCK`:

```c
#include <stdio.h>
#include <unistd.h>
#include <fcntl.h>
#include <errno.h>

int main() {
    int fd[9];
    pipe(fd);
    fcntl(fd, F_SETFL, O_NONBLOCK); // set the read end to non-blocking

    char buf;
    ssize_t n = read(fd, buf, 100);
    if (n == -1 && errno == EAGAIN) {
        printf("No data to read, non-blocking read returned immediately\n");
    } else if (n > 0) {
        buf[n] = '\0';
        printf("Read: %s\n", buf);
    }
    close(fd);
    close(fd[10]);
    return 0;
}
```
*A non-blocking call returns -1 immediately if no data is available and sets `errno` to `EAGAIN`.*[6][5]

***

## Summary Table

| Type         | Behavior                                                                    | Example Code                 |
|--------------|-----------------------------------------------------------------------------|------------------------------|
| Blocking     | Waits for completion, halts program flow                                    | Standard `read()`/`write()`  |
| Non-Blocking | Returns immediately, allowing for other work if operation can't complete    | `fcntl(fd, F_SETFL, O_NONBLOCK)` + `read()` |

