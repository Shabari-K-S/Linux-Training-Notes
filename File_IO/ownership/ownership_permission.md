# Ownership and Permissions Management: chown(), fchown(), chmod(), fchmod()

### Overview
These system calls allow changing the **owner (user and group)** and **permissions (mode bits)** of files. They are fundamental for access control and security in Unix-like systems.

***

### chown()

- **Purpose:** Change the owner (user ID) and group (group ID) of a file by its path.
- **Prototype:**  
  ```c
  int chown(const char *pathname, uid_t owner, gid_t group);
  ```
- **Parameters:**  
  - `pathname`: Path to the file.
  - `owner`: New user ID (or `-1` to leave unchanged).
  - `group`: New group ID (or `-1` to leave unchanged).
- **Behavior:** Changes ownership of the file specified by path.
- **Return:** 0 on success, -1 on error (with errno set).

***

### fchown()

- **Purpose:** Change owner and group of an open file descriptor.
- **Prototype:**  
  ```c
  int fchown(int fd, uid_t owner, gid_t group);
  ```
- **Use case:** When already working with an open file descriptor, avoiding path lookup.
- **Returns:** 0 on success, -1 on failure.

***

### chmod()

- **Purpose:** Change the permission mode bits of a file by its path.
- **Prototype:**  
  ```c
  int chmod(const char *pathname, mode_t mode);
  ```
- **Parameters:**  
  - `pathname`: Path to the file.
  - `mode`: New permission bits (e.g., `0644`).
- **Behavior:** Sets the access mode (permission bits) of the file.
- **Return:** 0 on success, -1 on error.

***

### fchmod()

- **Purpose:** Change the permission bits of an open file descriptor.
- **Prototype:**  
  ```c
  int fchmod(int fd, mode_t mode);
  ```
- **Use case:** Change permissions when you have an open descriptor.
- **Return:** 0 on success, -1 on failure.

***

### Example Usage

```c
#include <sys/types.h>
#include <sys/stat.h>
#include <unistd.h>
#include <stdio.h>

int main() {
    // Change owner and group by path
    if (chown("example.txt", 1000, 1000) == -1) {
        perror("chown failed");
    }

    // Change permissions by path
    if (chmod("example.txt", 0644) == -1) {
        perror("chmod failed");
    }

    // Open file and change owner via descriptor
    int fd = open("example.txt", O_WRONLY);
    if (fd != -1) {
        if (fchown(fd, 1000, 1000) == -1)
            perror("fchown failed");
        if (fchmod(fd, 0600) == -1)
            perror("fchmod failed");
        close(fd);
    }
    return 0;
}
```

***

### Summary Table

| Syscall  | Operates On         | Changes                      | Path or FD  | Key Notes                        |
|----------|---------------------|------------------------------|-------------|---------------------------------|
| `chown()` | File path           | Owner UID and group GID      | Path        | Use -1 to keep owner or group unchanged |
| `fchown()`| Open file descriptor| Owner UID and group GID      | FD          | Works on already opened file    |
| `chmod()` | File path           | Permission mode bits (rwx)   | Path        | Change read/write/execute bits  |
| `fchmod()`| Open file descriptor| Permission mode bits         | FD          | Modify permissions via FD       |

***

These syscalls provide essential control over who owns a file and who can do what with it, fundamental to Unix permissions and security model.

