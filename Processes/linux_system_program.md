# Linux System Program

 - In this we are going to see about the file operations, system calls, and library functions, blocking and non-blocking calls, atomic operations.
 - *Signal* - Signal handlers, sending signals to process, Default signal handlers.
 - *Memory Management* - Process Virtual Memory management, Memory segments( code, data, stack, heap ).
 - *POSIX Threads* - Thread creation, thread termination, thread id, Joinable and detachable threads.
 - *Thread Synchtonisation* - Mutex, Condition Variables


### 🔧 **Header Files Used**
```c
#include <stdio.h>      // For printf() and perror()
#include <fcntl.h>      // For open() and file control options
#include <unistd.h>     // For access(), unlink(), write(), close()
```
```
```

#### 1. **Define the File Name**
```c
const char *filename = "example.txt";
```
- This sets the name of the file you want to create.

#### 2. **Check if the File Already Exists**
```c
if (access(filename, F_OK) == 0)
```
- `access()` checks if the file exists.
- `F_OK` means "check for existence".
- If the file exists, the condition is true.

#### 3. **Delete the Existing File**
```c
if (unlink(filename) == -1) {
    perror("Error deleting the file");
    return 1;
}
```
- `unlink()` deletes the file.
- If deletion fails, `perror()` prints the error message.

#### 4. **Create a New File**
```c
int fd = open(filename, O_CREAT | O_WRONLY, 0644);
```
- `open()` creates the file with:
  - `O_CREAT`: Create the file if it doesn't exist.
  - `O_WRONLY`: Open for writing only.
  - `0644`: File permissions (owner can read/write, others can read).

#### 5. **Check for Errors in File Creation**
```c
if (fd == -1) {
    perror("Error creating the file");
    return 1;
}
```
- If `open()` fails, print an error and exit.

#### 6. **Write Content to the File**
```c
const char *content = "This is a newly created file.\n";
write(fd, content, sizeof(char) * strlen(content));
```
- `write()` writes the string to the file.
- `strlen(content)` gets the length of the string.

#### 7. **Close the File**
```c
close(fd);
```
- Always close the file to free system resources.

### ✅ **Output**
- If the file already exists:  
  `Existing file deleted.`  
  `File created successfully.`

- If the file doesn't exist:  
  `File created successfully.`

