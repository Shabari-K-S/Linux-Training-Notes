# Duplicating File Descriptors: dup(), dup2(), dup3()

### Overview
The **dup family of syscalls** create copies of existing file descriptors. The duplicated descriptors refer to the same underlying open file description, sharing file offsets and flags, but have their own independent file descriptor flags.

***

### dup()

- **Function:** Creates a copy of the given file descriptor `oldfd`.
- **New descriptor:** The new file descriptor returned is the lowest-numbered unused file descriptor.
- **Use cases:** Simple duplication when new descriptor value doesn't matter.
- **Prototype:**  
  ```c
  int dup(int oldfd);
  ```
- **Behavior:** Original and new descriptor can be used interchangeably. They share file offset and status flags.
- **Example:**

```c
int fd = open("file.txt", O_WRONLY|O_CREAT, 0644);
int newfd = dup(fd);  // Copies fd to newfd (lowest unused)

write(newfd, "Hello from dup\n", 16);
write(fd, "Writing from original fd\n", 25);
```

***

### dup2()

- **Function:** Duplicates `oldfd` onto `newfd`.
- **Key difference:** You specify the new file descriptor number (`newfd`).
- If `newfd` was open, it is silently closed before duplication.
- **Prototype:**  
  ```c
  int dup2(int oldfd, int newfd);
  ```
- **Use cases:** Useful for redirecting standard input/output/error by specifying fixed descriptors 0, 1, 2.
- **Example:**

```c
int fd = open("output.log", O_WRONLY|O_CREAT|O_TRUNC, 0644);
dup2(fd, STDOUT_FILENO);  // Redirect stdout to file
close(fd);

printf("This goes to output.log\n");  // stdout redirected
```

- **Notes:**
  - `dup2()` closes `newfd` if open, then duplicates `oldfd` to `newfd`.
  - Both descriptors point to the same open file description.

***

### dup3()

- Introduced as an extension of `dup2()`.
- Takes an additional `flags` argument to control behavior.
- **Key advantages:**
  - Can atomically set the `O_CLOEXEC` flag on the duplicated descriptor, ensuring it closes on exec.
  - Fails if `oldfd == newfd`, unlike `dup2` which allows it.
- **Prototype:**  
  ```c
  int dup3(int oldfd, int newfd, int flags);
  ```
- **Flags:**
  - `O_CLOEXEC`: Set close-on-exec flag on newfd.
- **Use cases:** More control over new descriptor flags; preferred over dup2 in modern code.
- **Example:**

```c
int fd = open("file.txt", O_WRONLY|O_CREAT, 0644);
int newfd = dup3(fd, 10, O_CLOEXEC);
```

***

### Common Usage in Shell and Daemon Programming

- Redirecting **standard input/output/error** by duplicating file descriptors.
- Example: Redirecting stdout to a file in a shell:

```c
int fd = open("logfile.txt", O_WRONLY|O_CREAT|O_TRUNC, 0644);
if (fd < 0) { perror("open"); exit(1); }
dup2(fd, STDOUT_FILENO);  // stdout redirected to file
close(fd);
execlp("ls", "ls", NULL);  // output of ls goes into logfile.txt
```

- Daemons often use these syscalls to redirect logs or input/output streams to files or devices.
- Duplicating descriptors preserves underlying open file status and sharing of properties such as offset, making these syscalls crucial for process I/O setup.

***

### Summary Table

| Syscall | Signature                         | Key Characteristics                                             | Use Case                           |
|---------|---------------------------------|-----------------------------------------------------------------|----------------------------------|
| `dup`   | `int dup(int oldfd);`            | Duplicates fd to lowest unused descriptor                       | Simple duplication                |
| `dup2`  | `int dup2(int oldfd, int newfd);`| Duplicates oldfd to newfd, closing newfd if open                | Redirect standard FDs (0,1,2)    |
| `dup3`  | `int dup3(int oldfd, int newfd, int flags);` | Like dup2, but can set flags (e.g., `O_CLOEXEC`), fails if oldfd==newfd | Greater control on flags and atomicity |

***

### References
- Linux man pages: dup(2), dup2(2), dup3(2)
- GeeksforGeeks dup/dup2 system calls overview

***

This explanation covers usage, behavior, and practical examples with shell and daemon scenarios to understand descriptor duplication and redirection effectively. If needed, code snippets for shell-like redirection or daemon logging can be provided.

***

# fcntl() System Call: Control and Querying of File Descriptors

### Overview
The **fcntl()** syscall is a versatile interface to perform various operations on file descriptors. It allows querying, duplicating, and modifying file descriptors' properties, managing file locks, and altering descriptor flags.

***

### Common Operations of fcntl()

#### 1. Duplicating File Descriptors
- `fcntl()` can duplicate a file descriptor similarly to `dup()` but with more control using `F_DUPFD` or `F_DUPFD_CLOEXEC`.
- **F_DUPFD** creates a duplicate with the lowest available file descriptor number ≥ specified argument.
- **F_DUPFD_CLOEXEC** additionally sets the close-on-exec flag.
- Prototype:
  ```c
  int fcntl(int fd, int cmd, int arg);
  // cmd = F_DUPFD or F_DUPFD_CLOEXEC
  // arg = minimum new fd number
  ```
- Returns the new file descriptor or -1 on error.

#### 2. Setting and Getting File Status Flags
- Get current flags:  
  ```c
  int flags = fcntl(fd, F_GETFL);
  ```
- Modify flags (e.g., set or clear `O_NONBLOCK`):  
  ```c
  fcntl(fd, F_SETFL, flags | O_NONBLOCK);   // Enable non-blocking
  fcntl(fd, F_SETFL, flags & ~O_NONBLOCK);  // Disable non-blocking
  ```
- Typical usage is to read flags, change specific bits, then set flags to avoid overwriting unrelated bits.

#### 3. File Locking
- Advisory locking can be implemented using `fcntl()` with commands:
  - `F_SETLK`: Set file lock (non-blocking).
  - `F_SETLKW`: Set lock and wait if blocked.
  - `F_GETLK`: Poll to check for locks.
- Lock types:  
  - `F_RDLCK`: Shared/read lock.  
  - `F_WRLCK`: Exclusive/write lock.  
  - `F_UNLCK`: Unlock.
- Locks are placed on file regions specified by the `struct flock` parameter (offset, length).

#### 4. Changing Other Descriptor Attributes
- Control close-on-exec flag:  
  ```c
  int flags = fcntl(fd, F_GETFD);
  fcntl(fd, F_SETFD, flags | FD_CLOEXEC);   // Set close-on-exec flag
  ```
- Change signal owner or signal behavior for sockets with:
  - `F_SETOWN`, `F_GETOWN`
  - `F_SETSIG`

***

### Example Code Snippets

#### Enable Non-blocking on a Descriptor

```c
#include <fcntl.h>

int set_nonblocking(int fd) {
    int flags = fcntl(fd, F_GETFL, 0);
    if (flags == -1) return -1;
    return fcntl(fd, F_SETFL, flags | O_NONBLOCK);
}
```

#### Duplicate Descriptor with Close-on-exec

```c
int dupfd = fcntl(oldfd, F_DUPFD_CLOEXEC, 0);
if (dupfd == -1) {
    perror("fcntl F_DUPFD_CLOEXEC");
}
```

#### Lock a File Region (Write Lock)

```c
#include <fcntl.h>
#include <unistd.h>

struct flock fl;
fl.l_type = F_WRLCK;    // Write lock
fl.l_whence = SEEK_SET;
fl.l_start = 0;         // From beginning
fl.l_len = 0;           // Lock the whole file
fl.l_pid = getpid();

if (fcntl(fd, F_SETLK, &fl) == -1) {
    perror("fcntl lock failed");
}
```

#### Unlock the File Region

```c
fl.l_type = F_UNLCK;
fcntl(fd, F_SETLK, &fl);
```

***

### Summary Table

| Operation             | Command (cmd)      | Description                          | Key Notes                          |
|-----------------------|--------------------|------------------------------------|-----------------------------------|
| Duplicate descriptor   | F_DUPFD, F_DUPFD_CLOEXEC | Duplicate fd with control         | Can specify min fd, set close-on-exec |
| Get file status flags  | F_GETFL            | Retrieve flags like O_NONBLOCK     | Returns flags                      |
| Set file status flags  | F_SETFL            | Set file status flags              | Often used to toggle non-blocking |
| Get descriptor flags   | F_GETFD            | Get flags like FD_CLOEXEC          | Descriptor-related flags           |
| Set descriptor flags   | F_SETFD            | Set descriptor flags               | Set/clear close-on-exec            |
| File locking           | F_SETLK, F_SETLKW, F_GETLK | Advisory file locks maintenance | Use with struct flock              |

***

### Additional Notes
- Locks set via fcntl() are **advisory**, meaning they require cooperating processes.
- Non-blocking mode affects how I/O syscalls behave; typically they return `EAGAIN` if operation would block.
- Close-on-exec flag prevents descriptor leakage to child processes after `exec()`.

***

This comprehensive explanation with practical code covers how to use fcntl() to duplicate descriptors, set flags like `O_NONBLOCK`, lock files, and control descriptor attributes, essential in system programming.
