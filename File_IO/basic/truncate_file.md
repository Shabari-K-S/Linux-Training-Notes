# Truncating Files: truncate() and ftruncate()

***

### Overview

- Both `truncate()` and `ftruncate()` system calls are used to **adjust the size** of a regular file.
- They can **shrink** or **extend** a file to a specified length.
- When extending, new bytes are filled with zeros ('\0').
- They update file metadata timestamps (`st_ctime` and `st_mtime`) but **do not change** the file offset.

***

### truncate()

- **Purpose:** Adjust the size of a file specified by its **pathname**.
- **Prototype:**  
  ```c
  #include <unistd.h>
  int truncate(const char *path, off_t length);
  ```
- **Parameters:**  
  - `path`: Path to the file.
  - `length`: New size for the file in bytes.
- **Behavior:**  
  - If `length` is less than current file size, file is truncated and extra data lost.
  - If `length` is greater, file is extended and extended part reads as zeros.
  - File mode must allow writing to the file.
- **Return:**  
  - Returns 0 on success, -1 on error (errno set).
- **Errors:**  
  - `EACCES`: Permission denied.
  - `EFAULT`: Path invalid.
  - `EFBIG`, `EINVAL`: Invalid length.
  - `EIO`: I/O error.
  - `EISDIR`: Specified file is directory.
  - `ENOENT`: File does not exist.
  - And others (see man pages for complete list).

***

### ftruncate()

- **Purpose:** Adjust the size of an open file specified by a **file descriptor**.
- **Prototype:**  
  ```c
  #include <unistd.h>
  int ftruncate(int fd, off_t length);
  ```
- **Parameters:**  
  - `fd`: Open file descriptor.
  - `length`: New file size in bytes.
- **Behavior:** Same as `truncate()`, but operates on an open descriptor.
- The file must be opened with write permissions.
- **Return:**  
  - 0 on success, -1 on error with errno set.
- **Errors:**  
  - `EBADF`: Invalid file descriptor.
  - `EINVAL`: Invalid length or file type.
  - Others similar to `truncate()`.

***

### Important Notes

- These syscalls do **not** modify the file pointer (offset).
- Can be used to shrink or enlarge files.
- When enlarging files, the added bytes read as zeros.
- The set-user-ID and set-group-ID bits on regular files may be cleared following a successful truncation for security.
- Large file support uses variants like `truncate64()` and `ftruncate64()` on some systems, usually transparent to user code via glibc.

***

### Example Usage

```c
#include <unistd.h>
#include <fcntl.h>
#include <stdio.h>

int main() {
    // Using truncate() to set size by path
    if (truncate("example.txt", 1024) == -1) {
        perror("truncate");
    } else {
        printf("File truncated to 1024 bytes\n");
    }

    // Using ftruncate() on open fd
    int fd = open("example.txt", O_WRONLY);
    if (fd == -1) {
        perror("open");
        return 1;
    }
    if (ftruncate(fd, 512) == -1) {
        perror("ftruncate");
    } else {
        printf("File truncated to 512 bytes\n");
    }
    close(fd);
    return 0;
}
```

***

### Summary Table

| Syscall    | Operates on     | Purpose                               | Requirements     | Return Value          |
|------------|-----------------|-------------------------------------|------------------|-----------------------|
| `truncate()` | File path       | Set file size to exact length       | Writable file    | 0 success, -1 on error |
| `ftruncate()` | File descriptor | Set file size to exact length       | Writable fd      | 0 success, -1 on error |

***

These syscalls are integral for explicit control over file sizes, useful in applications managing log truncation, file preallocation, sparse files, or shared memory objects.


