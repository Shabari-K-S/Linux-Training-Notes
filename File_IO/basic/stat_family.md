# Stat Family of System Calls: stat(), fstat(), lstat()

### Overview
The stat family provides detailed metadata about files, directories, and special files. They fill a structure with information like file size, ownership, permissions, timestamps, and device IDs, enabling programs to inspect file properties.

***

### stat()

- **Purpose:** Retrieve metadata about a file given its path.
- **Prototype:**  
  ```c
  int stat(const char *pathname, struct stat *statbuf);
  ```
- **Behavior:** Follows symbolic links; metadata refers to the target file.
- **Use case:** Query attributes of regular files, directories, device files by path.

***

### lstat()

- **Purpose:** Like `stat()`, but does **not** follow symbolic links.
- **Prototype:**  
  ```c
  int lstat(const char *pathname, struct stat *statbuf);
  ```
- **Behavior:** If `pathname` is a symbolic link, returns metadata about the link itself, not the target.
- **Use case:** Inspect symbolic link attributes.

***

### fstat()

- **Purpose:** Retrieve metadata about an open file descriptor.
- **Prototype:**  
  ```c
  int fstat(int fd, struct stat *statbuf);
  ```
- **Behavior:** Useful when already working with an open file, avoiding need for pathname.
- **Use case:** Query file metadata using file descriptor.

***

### The stat structure (`struct stat`)

Typical fields include (may vary by platform):

| Field           | Description                              |
|-----------------|------------------------------------------|
| `st_mode`       | File mode (type and permissions)         |
| `st_ino`        | Inode number                             |
| `st_dev`        | ID of device containing the file        |
| `st_nlink`      | Number of hard links                     |
| `st_uid`        | User ID of owner                        |
| `st_gid`        | Group ID of owner                       |
| `st_size`       | Total size in bytes                      |
| `st_atime`      | Time of last access                      |
| `st_mtime`      | Time of last modification                |
| `st_ctime`      | Time of last status change               |
| `st_blksize`    | Block size for filesystem I/O            |
| `st_blocks`     | Number of blocks allocated               |

***

### Example Usage

```c
#include <sys/stat.h>
#include <stdio.h>

int main() {
    struct stat sb;
    if (stat("example.txt", &sb) == -1) {
        perror("stat");
        return 1;
    }

    printf("File size: %ld bytes\n", sb.st_size);
    printf("Permissions: %o\n", sb.st_mode & 0777);
    printf("Last modified: %ld\n", sb.st_mtime);
    return 0;
}
```

***

### Summary Table

| Syscall  | Path or File Descriptor | Follows Symlinks | Use Case                                              |
|----------|------------------------|------------------|------------------------------------------------------|
| `stat()`  | Path                   | Yes              | Get metadata about file or directory, following links|
| `lstat()` | Path                   | No               | Get metadata about symbolic link itself              |
| `fstat()` | File descriptor        | N/A              | Get metadata about open file descriptor              |

***

This explanation covers how the stat family syscalls provide access to rich file metadata like size, permissions, ownership, and timestamps, fundamental to many system and application tasks.

