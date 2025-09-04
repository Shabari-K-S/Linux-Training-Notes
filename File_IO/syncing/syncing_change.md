# Syncing Changes with System Calls: fsync(), fdatasync(), and sync()

***

### fsync()

- **Purpose:**  
  Forces all modified data and metadata of the file referred to by the open file descriptor to be flushed to the underlying storage device, ensuring durability.

- **Prototype:**  
  ```c
  int fsync(int fd);
  ```

- **Parameters:**  
  - `fd`: File descriptor of an open file to sync.

- **Behavior:**  
  - Blocks until all in-core (cached) modifications to the file's data and metadata have been physically written to disk.
  - Flushes file contents, inode metadata (timestamps, size, etc.), and other associated data.
  - Does *not* guarantee directory entries containing the file have been flushed; flushing the directory separately may be needed.

- **Return:**  
  - Returns `0` on success.  
  - Returns `-1` on error and sets `errno`.

- **Common Errors:**
  - `EBADF`: `fd` is not valid or not open for writing.
  - `EIO`: I/O error occurred during synchronization.
  - `EINVAL`: Invalid file descriptor or special file that cannot be synced.

***

### fdatasync()

- **Purpose:**  
  Similar to `fsync()`, but may avoid flushing some metadata not needed for data integrity (like access times), providing efficiency improvements.

- **Prototype:**  
  ```c
  int fdatasync(int fd);
  ```

- **Parameters:**  
  - `fd`: File descriptor to sync.

- **Behavior:**  
  - Ensures that file data and essential metadata (like file size) are flushed to disk.
  - May avoid flushing metadata like file modification times (`st_mtime`) or access times (`st_atime`).

- **Return:**  
  - Returns `0` on success.  
  - Returns `-1` on error and sets `errno`.

- **Use Case:**  
  Preferred over `fsync()` when applications do not require all metadata to be fully flushed, improving performance without risking data corruption.

***

### sync()

- **Purpose:**  
  Initiates asynchronous flush of all dirty filesystem buffers to disk across all mounted file systems.

- **Prototype:**  
  ```c
  void sync(void);
  ```

- **Behavior:**  
  - Schedules all cached data and metadata on the system to be written to the disk.
  - Does not wait for the write-back to complete before returning.
  - Used for global system-wide syncing (e.g., before shutdown or after heavy writes).

- **Return:**  
  - No return value.

- **Use Case:**  
  Flushes all delayed writes system-wide but does *not* guarantee that writes are complete upon return.

***

### Example Usage of fsync()

```c
#include <fcntl.h>
#include <unistd.h>
#include <stdio.h>

int main() {
    int fd = open("file.txt", O_WRONLY | O_CREAT, 0644);
    if (fd == -1) {
        perror("open");
        return 1;
    }

    write(fd, "Important data\n", 15);

    // Ensure data and metadata are flushed to disk
    if (fsync(fd) == -1) {
        perror("fsync");
        close(fd);
        return 1;
    }

    close(fd);
    return 0;
}
```

***

### Summary Table

| System Call | Scope                          | Syncs Data | Syncs Metadata | Blocking Behavior                   | Common Use                            |
|-------------|--------------------------------|------------|----------------|-----------------------------------|-------------------------------------|
| `fsync()`    | Single file descriptor          | Yes        | Yes            | Blocks until complete             | Ensure durability for a specific file |
| `fdatasync()`| Single file descriptor          | Yes        | Essential only | Blocks until complete             | Efficient syncing without full metadata flush |
| `sync()`     | System-wide                    | Yes        | Yes            | Initiates asynchronously, returns immediately | Global flush of all filesystems      |

***

This detailed documentation covers the system call interfaces, behavior, return values, and use cases for syncing file data to disk to ensure durability and prevent data loss.

