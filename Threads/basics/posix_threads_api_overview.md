# POSIX Threads API Overview (pthread Library)

***

### Theory

- **POSIX Threads (pthreads)** is a standardized API defined by the IEEE POSIX.1c standard for multithreading in C/C++.
- It provides a consistent interface for creating, managing, and synchronizing threads across POSIX-compliant operating systems such as Linux, macOS, and others.
- Threads created using pthreads run concurrently within the same process, sharing memory space but having individual thread-specific data like stack and registers.
- The pthread library enables parallel execution and efficient resource utilization on multi-core and multiprocessor systems.
- It defines thread management functions, synchronization primitives (mutexes, condition variables, read-write locks, spinlocks), and thread-specific data APIs.

***

### Key pthread Library Functions

1. **Thread Management**
   - `pthread_create()`: Create a new thread.
   - `pthread_join()`: Wait for a thread to terminate.
   - `pthread_exit()`: Terminate the calling thread.
   - `pthread_detach()`: Mark a thread as detached, allowing resources to be reclaimed automatically.

2. **Mutexes (Mutual Exclusion Locks)**
   - Prevent data races by serializing access to shared resources.
   - Functions: `pthread_mutex_init()`, `pthread_mutex_lock()`, `pthread_mutex_unlock()`, `pthread_mutex_destroy()`.

3. **Condition Variables**
   - Enable threads to wait for certain conditions while releasing locks.
   - Functions: `pthread_cond_init()`, `pthread_cond_wait()`, `pthread_cond_signal()`, `pthread_cond_broadcast()`, `pthread_cond_destroy()`.

4. **Read-Write Locks**
   - Allow concurrent read access while ensuring exclusive write access.
   - Functions: `pthread_rwlock_init()`, `pthread_rwlock_rdlock()`, `pthread_rwlock_wrlock()`, `pthread_rwlock_unlock()`, `pthread_rwlock_destroy()`.

5. **Spinlocks**
   - Low-overhead locking primitives useful for short critical sections, especially in SMP environments.
   - Functions: `pthread_spin_init()`, `pthread_spin_lock()`, `pthread_spin_unlock()`, `pthread_spin_destroy()`.

6. **Thread-specific Data**
   - Use `pthread_key_create()`, `pthread_setspecific()`, and `pthread_getspecific()` for thread-local storage.

***

### Example Code: Creating and Joining a Thread

```c
#include <pthread.h>
#include <stdio.h>

void* print_message(void* arg) {
    char* message = (char*)arg;
    printf("%s\n", message);
    return NULL;
}

int main() {
    pthread_t thread;
    const char* msg = "Hello from POSIX thread!";

    if (pthread_create(&thread, NULL, print_message, (void*)msg) != 0) {
        perror("pthread_create");
        return 1;
    }

    pthread_join(thread, NULL);

    printf("Thread finished execution\n");
    return 0;
}
```

***

### Dos and Don’ts

| Dos                                                 | Don’ts                                                  |
|-----------------------------------------------------|---------------------------------------------------------|
| Always check return values of pthread functions     | Don’t neglect handling pthread errors                   |
| Use synchronization primitives to protect shared data | Don’t access shared data without synchronization         |
| Properly join or detach threads to avoid resource leaks | Don’t leave threads unmanaged causing resource exhaustion |
| Use thread-safe functions within threads            | Don’t call non-thread-safe functions or global variables irresponsibly |
| Initialize synchronization objects before use       | Don’t use uninitialized mutexes or condition variables  |
| Clean up mutexes, condition variables after use     | Don’t forget to destroy synchronization primitives      |

***

### Summary Table

| Feature                 | Description                                           | Example Function       |
|-------------------------|-------------------------------------------------------|------------------------|
| Thread Creation         | Creates new concurrent thread                         | `pthread_create()`      |
| Thread Termination      | Terminates a thread                                   | `pthread_exit()`        |
| Thread Synchronization  | Mutexes, condition variables, read-write locks        | `pthread_mutex_lock()`, `pthread_cond_wait()` |
| Thread Join/Detsach     | Waits for thread completion or detaches thread        | `pthread_join()`, `pthread_detach()` |

***

This documentation gives a thorough overview of the POSIX Threads API (`pthread` library), outlining the key functions, usage patterns, and best practices for safe and efficient multithreaded programming.
