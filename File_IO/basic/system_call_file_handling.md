# File Operations in C: open(), close(), lseek(), read()

## open()

- **Purpose:** Opens a file and returns a file descriptor for subsequent read/write operations.
- **Header:** `<fcntl.h>`
- **Syntax:**  
  ```c
  int open(const char *pathname, int flags, mode_t mode);
  ```
- **Parameters:**  
  - `pathname`: Path to the file to open (absolute or relative).  
  - `flags`: Controls how the file is opened (e.g., `O_RDONLY`, `O_WRONLY`, `O_RDWR`, `O_CREAT`, `O_APPEND`, `O_TRUNC`). Must include one access mode flag.  
  - `mode` (optional): File permission bits used when creating a new file (e.g., `0644`).
- **Returns:**  
  - On success: a non-negative integer (file descriptor).  
  - On error: `-1` and sets `errno`.
- **Remarks:**  
  - The returned file descriptor is used for further I/O operations.  
  - If `O_CREAT` is used, `mode` must be specified to indicate file permissions.  
  - The file offset is initially set to the beginning of the file.

## close()

- **Purpose:** Closes a file descriptor, releasing resources.
- **Header:** `<unistd.h>`
- **Syntax:**  
  ```c
  int close(int fd);
  ```
- **Parameters:**  
  - `fd`: File descriptor to close.
- **Returns:**  
  - `0` on success, `-1` on error.
- **Remarks:**  
  - All subsequent operations on the closed descriptor will fail.  
  - Important to always close opened files to avoid resource leaks.

## lseek()

- **Purpose:** Repositions the file offset (read/write pointer) associated with the file descriptor.
- **Header:** `<unistd.h>`
- **Syntax:**  
  ```c
  off_t lseek(int fd, off_t offset, int whence);
  ```
- **Parameters:**  
  - `fd`: File descriptor.  
  - `offset`: Number of bytes to offset.  
  - `whence`: Directive for offset meaning, one of:  
    - `SEEK_SET`: Set offset to `offset`.  
    - `SEEK_CUR`: Set offset to current position + `offset`.  
    - `SEEK_END`: Set offset to end of file + `offset`.
- **Returns:**  
  - New offset location on success (`off_t`).  
  - `-1` on error.
- **Remarks:**  
  - Allows non-sequential file access.  
  - Can be used to skip to a particular position for reading or writing.

## read()

- **Purpose:** Reads bytes from a file into a buffer.
- **Header:** `<unistd.h>`
- **Syntax:**  
  ```c
  ssize_t read(int fd, void *buf, size_t count);
  ```
- **Parameters:**  
  - `fd`: File descriptor to read from.  
  - `buf`: Pointer to buffer where data will be stored.  
  - `count`: Number of bytes to read.
- **Returns:**  
  - Number of bytes read on success (may be less than `count`).  
  - `0` indicates end-of-file.  
  - `-1` on error.
- **Remarks:**  
  - Advances the file offset by the number of bytes read.  
  - Data is read starting from the current offset set by `open` or `lseek`.


