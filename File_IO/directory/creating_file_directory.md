# Creating Files & Directories: creat() and mkdir() System Calls

### creat()

- **Purpose:** Creates a new file or truncates an existing file to zero length.
- **Prototype:**  
  ```c
  int creat(const char *pathname, mode_t mode);
  ```
- **Parameters:**  
  - `pathname`: path of the file to create.
  - `mode`: permission bits for the new file (affected by the process's umask).
- **Behavior:**  
  - If the file exists, it is truncated to zero length.
  - If the file does not exist, it is created.
  - The file is opened for writing (equivalent to `open(pathname, O_CREAT | O_WRONLY | O_TRUNC, mode)`).
- **Return:**  
  - On success, returns a file descriptor opened for writing.
  - On failure, returns -1 and sets errno.
- **Example:**

```c
int fd = creat("example.txt", 0644);
if (fd == -1) {
    perror("creat error");
} else {
    // Use the file descriptor
    write(fd, "Hello, world!\n", 14);
    close(fd);
}
```

***

### mkdir()

- **Purpose:** Creates a new directory.
- **Prototype:**  
  ```c
  int mkdir(const char *pathname, mode_t mode);
  ```
- **Parameters:**  
  - `pathname`: path of the directory to create.
  - `mode`: permissions for the new directory (affected by umask).
- **Behavior:**  
  - Creates an empty directory with specified permissions.
  - Permissions are modified by the process's umask.
  - Owner is set to effective user ID.
  - Group ownership is inherited from the parent directory if setgid bit is set.
- **Return:**  
  - Returns 0 on success.
  - Returns -1 with errno set on failure.
- **Example:**

```c
int ret = mkdir("newdir", 0755);
if (ret == -1) {
    perror("mkdir error");
} else {
    printf("Directory created.\n");
}
```

***

### Notes

- `mkdir()` creates directories, not files, and is used during filesystem organization.
- `creat()` is a simplified interface to open files for writing, always truncating or creating.
- File and directory modes are affected by the process's **umask**, which restricts permissions.
- For relative paths, the directories or files are created relative to the current working directory.

***

### Summary Table

| Syscall | Purpose                   | Parameters                           | Returns                   |
|---------|---------------------------|------------------------------------|---------------------------|
| `creat()` | Create or truncate file   | `pathname`, `mode` (file permissions) | File descriptor or -1 (error) |
| `mkdir()` | Create directory          | `pathname`, `mode` (directory permissions) | 0 on success, -1 on error    |

***

This explanation covers the creation of files and directories at the system call level, fundamental to file management operations in Unix/Linux systems.

