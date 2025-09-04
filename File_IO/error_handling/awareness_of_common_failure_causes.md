# Awareness of Common Failure Causes in System Calls

***

### Theory: Common Causes for System Call Failures

1. **Permission Denied (`EACCES`, `EPERM`)**
   - Occurs when the process does not have the needed access rights to a file, directory, or resource.
   - Examples:
     - Reading a file without read permission.
     - Writing to a file without write permission.
     - Executing a file without execute permissions.
     - Trying to open restricted device files.
   - Can also appear when trying to change ownership or mode without sufficient privileges.

2. **Bad File Descriptor (`EBADF`)**
   - Happens when a file descriptor passed to a syscall is invalid.
   - Common causes:
     - Using a descriptor that was never opened.
     - Using a descriptor closed earlier.
     - Passing negative or out-of-range integers.
   - Can also occur if permissions for the descriptor do not match operation (e.g., reading from write-only fd).

3. **Full Filesystem / No Space Left (`ENOSPC`)**
   - Filesystem is full or quota limits reached.
   - Occurs on write, truncate, and create operations.
   - Data cannot be written until space is freed.

4. **Interrupted System Calls (`EINTR`)**
   - Signal interrupts a blocking syscall before completion.
   - Common in operations like `read()`, `write()`, `select()`, `sleep()`.
   - Must handle by retrying or gracefully aborting.

***

### Example Code Demonstrating Handling of Common Failures

```c
#include <stdio.h>
#include <fcntl.h>
#include <errno.h>
#include <string.h>
#include <unistd.h>

ssize_t safe_read(int fd, void *buf, size_t count) {
    ssize_t ret;
    while (1) {
        ret = read(fd, buf, count);
        if (ret == -1) {
            if (errno == EINTR) {
                // Retry if interrupted
                continue;
            } else if (errno == EBADF) {
                fprintf(stderr, "Bad file descriptor\n");
                break;
            } else if (errno == EACCES) {
                fprintf(stderr, "Permission denied\n");
                break;
            } else {
                fprintf(stderr, "Read error: %s\n", strerror(errno));
                break;
            }
        }
        break;
    }
    return ret;
}

int main() {
    int fd = open("testfile.txt", O_RDONLY);
    if (fd == -1) {
        if (errno == EACCES) {
            perror("Open failed due to permission denied");
        } else {
            perror("Open failed");
        }
        return 1;
    }

    char buffer[100];
    ssize_t bytes = safe_read(fd, buffer, sizeof(buffer));
    if (bytes > 0) {
        write(STDOUT_FILENO, buffer, bytes);
    }
    close(fd);
    return 0;
}
```

***

### Dos & Don’ts when dealing with these errors

| Dos                                           | Don’ts                                           |
|-----------------------------------------------|-------------------------------------------------|
| Always check return values before using data  | Don’t ignore error codes or assume success      |
| Handle `EINTR` by retrying interrupted syscalls | Don’t treat `EINTR` as fatal error without retry|
| Validate all file descriptors before use      | Don’t use invalid/closed file descriptors       |
| Provide useful error messages via `strerror()` or `perror()` | Avoid cryptic or no error reporting            |
| For `ENOSPC`, alert user or clean up to free space | Don’t blindly retry without space management     |
| Use appropriate permissions for file access  | Don’t assume permission will always be granted |
| Close file descriptors on error to avoid leaks | Don’t leak resources when errors occur          |

***

### Additional Notes

- **Permissions:** Use `stat` or `access()` to verify file access rights before operations if necessary.
- **Bad FDs:** Track descriptor states carefully; tools like static analyzers or sanitizers help detect misuse.
- **EINTR in Blocking Calls:** Loop on read/write/select to handle signal interruptions.
- **Full Disk:** Applications must handle quotas, prompting cleanup or user messages when space runs out.

***

### Summary Table

| Error Code   | Cause                       | Typical Syscalls Affected                  | Handling Strategy                    |
|--------------|-----------------------------|--------------------------------------------|------------------------------------|
| `EACCES`     | Permission denied            | open, read, write, chmod, chown            | Check permissions before access; fail gracefully with messages |
| `EBADF`      | Invalid file descriptor      | Any fd-based syscall (read, write, close)  | Validate fd; avoid reuse after close |
| `ENOSPC`     | No storage space left        | write, creat, truncate                      | Check disk space; alert user; cleanup|
| `EINTR`      | Interrupted by signal        | read, write, select, wait                   | Retry syscall unless otherwise needed|

***

Proper understanding and handling of these common failure causes ensure that software behaves predictably, improving reliability and user experience under adverse conditions.
