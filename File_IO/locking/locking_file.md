# Locking Files: lockf(), flock(), and fcntl()

### Overview
File locking is used to synchronize access to files and prevent race conditions in concurrent processes or threads. Unix-like systems provide several mechanisms:

- `lockf()`: Simplified interface for byte-range locking.
- `flock()`: Applies whole-file advisory locks.
- `fcntl()`: Provides flexible advisory byte-range locking with more control.

Locks are **advisory**, meaning cooperating processes must respect them.

***

### lockf()

- **Purpose:** Provides a simple interface to byte-range locking.
- **Prototype:**  
  ```c
  int lockf(int fd, int cmd, off_t len);
  ```
- **Commands (`cmd`):**  
  - `F_LOCK`: Acquire lock (blocks if not available).
  - `F_TLOCK`: Acquire lock (does not block, fails if unavailable).
  - `F_ULOCK`: Unlock.
  - `F_TEST`: Test for lock (returns 0 if none, -1 if locked).
- **Locks:** Applied on regions of the file (`len` bytes).
- **Use case:** Simple byte-range locking, mostly for legacy compatibility.
- **Note:** `lockf()` is a wrapper on `fcntl()` locks.

***

### flock()

- **Purpose:** Whole-file advisory locking.
- **Prototype:**  
  ```c
  int flock(int fd, int operation);
  ```
- **Operations (`operation`):**  
  - `LOCK_SH`: Acquire shared (read) lock.
  - `LOCK_EX`: Acquire exclusive (write) lock.
  - `LOCK_UN`: Release lock.
  - Optionally OR with `LOCK_NB` for non-blocking.
- **Characteristics:**  
  - Locks the entire file, no byte-range granularity.
  - Simpler API, often used in networked or database applications.
- **Use case:** Whole-file locking for simple synchronization.

***

### fcntl() File Locks

- **Purpose:** Flexible byte-range advisory locking.
- **Prototype:**  
  ```c
  int fcntl(int fd, int cmd, struct flock *lock);
  ```
- **Commands (`cmd`):**  
  - `F_SETLK`: Acquire or release lock (non-blocking).
  - `F_SETLKW`: Acquire lock, blocking if necessary.
  - `F_GETLK`: Check for conflicting locks.
- **Lock Types:**  
  - `F_RDLCK`: Shared (read) lock.
  - `F_WRLCK`: Exclusive (write) lock.
  - `F_UNLCK`: Unlock.
- **Lock Region:** Defined by fields in `struct flock` (start offset, length).
- **Use case:** Fine-grained locking with control over regions and blocking behavior.

***

### Example with fcntl() Locking

```c
#include <unistd.h>
#include <fcntl.h>
#include <stdio.h>

int lock_file(int fd) {
    struct flock fl;
    fl.l_type = F_WRLCK;    // Exclusive write lock
    fl.l_whence = SEEK_SET; // Reference from file start
    fl.l_start = 0;         // Start offset
    fl.l_len = 0;           // Lock entire file (0 means until EOF)
    fl.l_pid = getpid();

    if (fcntl(fd, F_SETLKW, &fl) == -1) {
        perror("fcntl lock");
        return -1;
    }
    return 0;
}

int unlock_file(int fd) {
    struct flock fl;
    fl.l_type = F_UNLCK;    // Unlock
    fl.l_whence = SEEK_SET;
    fl.l_start = 0;
    fl.l_len = 0;
    fl.l_pid = getpid();

    if (fcntl(fd, F_SETLK, &fl) == -1) {
        perror("fcntl unlock");
        return -1;
    }
    return 0;
}
```

***

### Summary Table

| Locking Mechanism | Lock Scope       | Lock Granularity      | Blocking Behavior | Use Case                       |
|-------------------|------------------|----------------------|-------------------|-------------------------------|
| `lockf()`         | Byte-range       | Byte-range           | Blocking/nonblocking | Simple byte-range locking      |
| `flock()`         | Whole file       | Entire file          | Blocking/nonblocking | Simple whole-file locking      |
| `fcntl()`         | Byte-range       | Byte-range           | Blocking/nonblocking | Flexible fine-grained locking  |

***

### Notes
- These locks are **advisory**; all processes must cooperate.
- `flock()` is not always compatible with `fcntl()` locks.
- Use `fcntl()` for precise control in complex applications.
- Locking avoids race conditions when multiple processes access shared files concurrently.

***

This comprehensive overview guides usage of file locking syscalls to prevent race conditions in concurrent environments.

