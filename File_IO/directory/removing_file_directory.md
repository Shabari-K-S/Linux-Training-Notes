# Removing Files & Directories: unlink() and rmdir() System Calls

### unlink()

- **Purpose:** Removes a **name** from the filesystem, deleting a file if it's the last link and no processes have it open.
- **Prototype:**  
  ```c
  int unlink(const char *pathname);
  ```
- **Behavior:**  
  - Deletes the directory entry named by `pathname`.
  - If it was the last link to the file and no file descriptors refer to it, the file's space is released.
  - If other links or open file descriptors exist, the file data remains until all references are gone.
  - Removing a symbolic link removes just the link, not the target.
  - Removing sockets, FIFOs, or devices unlinks the name, but open descriptors remain usable.
- **Return:** 0 on success, -1 on error (errno set).
- **Common errors:**  
  - `EISDIR` (Linux): unlinking a directory is not allowed.
  - `ENOENT`: file does not exist.
  - `EPERM`: permission denied due to sticky bit or filesystem restrictions.
- **Use case:** Delete files, symbolic links, and special files (except directories).

***

### rmdir()

- **Purpose:** Removes an **empty directory**.
- **Prototype:**  
  ```c
  int rmdir(const char *pathname);
  ```
- **Behavior:**  
  - Deletes the directory specified by pathname, but only if it is empty (contains only `.` and `..` entries).
  - Fails if the directory is not empty or has insufficient permissions.
- **Return:** 0 on success, -1 on error (errno set).
- **Common errors:**  
  - `ENOTEMPTY` or `EEXIST`: directory not empty.
  - `ENOENT`: directory does not exist.
  - `EPERM`: permission denied or sticky bit restrictions.
- **Use case:** Delete directories that are empty.

***

### Important Notes

- Use **unlink()** for removing files and symbolic links.
- Use **rmdir()** strictly for removing directories; trying to unlink a directory will fail.
- The inode and file data are released only when no references exist.
- Directories must be empty to remove with rmdir; otherwise, recursive removal (user-space) is needed.
- The related syscall **unlinkat()** can perform either unlinking or directory removal depending on flags.

***

### Example Usage

```c
#include <unistd.h>
#include <stdio.h>

int main() {
    // Remove a file
    if (unlink("example.txt") == -1) {
        perror("unlink failed");
    } else {
        printf("File deleted successfully\n");
    }

    // Remove an empty directory
    if (rmdir("emptydir") == -1) {
        perror("rmdir failed");
    } else {
        printf("Directory deleted successfully\n");
    }

    return 0;
}
```

***

### Summary Table

| Syscall  | Removes                    | Requirements                 | Return Value     | Notes                         |
|----------|----------------------------|-----------------------------|------------------|-------------------------------|
| `unlink()` | Files, symbolic links, special files | File must exist; not directories | 0 on success, -1 on error | Does not remove directories   |
| `rmdir()`  | Directories                 | Directory must be empty       | 0 on success, -1 on error | Only removes empty directories |

***

This explanation covers the core system calls used to delete files and directories on Unix-like systems reliably and safely.

