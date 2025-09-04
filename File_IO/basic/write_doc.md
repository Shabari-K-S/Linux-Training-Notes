# write() documentation

The write() syscall is a fundamental system call in Unix-like operating systems used to write data from a user buffer to a file descriptor. It takes three arguments: the file descriptor to write to, a pointer to the buffer containing the data, and the number of bytes to write. The call attempts to write up to the specified count of bytes and returns the number of bytes actually written. If an error occurs, it returns -1, and the global variable errno is set to indicate the specific error.

### Arguments of write() syscall
1. `int fd`: The file descriptor representing the open file or device to write to.
2. `const void *buf`: A pointer to the buffer containing the data to be written.
3. `size_t count`: The number of bytes to write from the buffer.

### Return Values
- On success, the return value is the number of bytes written, which may be less than the requested count.
- On failure, the return value is -1, and errno is set to indicate the error.
- Partial writes can occur; it is not guaranteed that the full count is written in one call.

### Error Handling
Common errors and their meanings include:
- `EINTR`: The call was interrupted by a signal before any data was written.
- `EBADF`: The file descriptor is not valid or is not open for writing.
- `EFAULT`: The buffer pointer points outside the accessible address space.
- `EINVAL`: The fd is not suitable for writing or an invalid argument was provided.
- `EIO`: A low-level I/O error occurred.
- `ENOSPC`: No space left on the device.
- `EPIPE`: The writing end of a pipe has been closed by the reader.

Applications should always check the return value for errors and handle partial writes by calling write() again if necessary.

### Behavior Notes
- The write() syscall can write to files, devices, pipes, or sockets.
- The actual number of bytes written may be less than requested.
- If writing to a pipe or socket, the call may block until space is available unless the descriptor is in non-blocking mode.

The syscall typically operates by placing fd, buf, and count into specific CPU registers and then triggering a software interrupt or CPU instruction to switch to kernel mode. The result, or error code, is returned in a register (e.g., RAX in x86-64). Error values are usually encoded as negative numbers in a range corresponding to -errno values.

This detailed documentation captures the essential aspects of the write syscall: arguments, return values, error handling, and kernel interface behavior.
