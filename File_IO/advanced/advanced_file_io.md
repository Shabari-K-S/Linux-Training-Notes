# Advanced File I/O 

## Topics

 - Advanced File I/O operation
 - Atomicity
 - What is Race condition
 - Fcntl() - system ----------
 - What is Blocking and non-Blocking I/O calls
 - File descriptor Table and open a file.
 - Inode of a file.

## Multi Processing/Threading

 - Linux provides a Multi Processing environment.
 - This means there are several process running parallelly in Linux system.
 - Each process based on its priority, The scheduler givers every process a definite time on CPU to execute.
 - Hence giving the user a virtual feeling as if all process are executing at same time and in parallel

## Race condition

A race condition is a situation where the result produced by two process (or thread) operating on shared resources depends in an unexpected way on the relative order in which the processes fain access to the CPU(s).

The image illustrates a **race condition** in file I/O, where two separate programs (or processes) try to write to the same file concurrently. Without synchronization, the resulting file contents can be unpredictable because the writes can interleave or overwrite each other.

Here’s a text-based diagram explaining the concept clearly:

 
```bash 
Program 1                    log.txt             Program 2
---------                    --------            ---------
fd = open(log.txt,O_RDWR)                        fd = open(log.txt,O_RDWR)
buf = 1000 bytes                                 buf = 1000 bytes
write(fd, buf, len(buf))     --------->          write(fd, buf, len(buf))

<-- Race Condition: writes overlap, causing unpredictable file content -->

```

### Explanation

- Both **Program 1** and **Program 2** open `log.txt` for reading and writing.
- Each has a buffer, e.g., 1000 bytes, and tries to write it to the file.
- If both programs write at (nearly) the same time, their writes may overlap, interleave, or corrupt each other.
- The final content of `log.txt` is **unpredictable** because no mechanism ensures that one program writes before the other finishes.
- This is a textbook example of a **race condition**, which can be avoided with file locking or other synchronization techniques.

This diagram and explanation show how unsynchronized file access by multiple programs can cause data loss or corruption due to race conditions.

