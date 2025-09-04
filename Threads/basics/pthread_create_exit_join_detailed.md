# Detailed Documentation of pthread_create(), pthread_exit(), and pthread_join()

***

### pthread_create()

- **Purpose:** Creates a new thread within the calling process.
- **Prototype:**
  ```c
  int pthread_create(pthread_t *thread, const pthread_attr_t *attr,
                     void *(*start_routine)(void *), void *arg);
  ```
- **Parameters:**
  - `thread`: Pointer to `pthread_t` where the thread ID will be stored.
  - `attr`: Pointer to thread attributes (or `NULL` for default).
  - `start_routine`: Function pointer the thread will execute.
  - `arg`: Argument passed to `start_routine`.
- **Behavior:**
  - Starts new thread executing `start_routine(arg)`.
  - Thread inherits signal mask and some context from creator.
  - If `start_routine` returns, it implicitly calls `pthread_exit()` with the return value.
  - On success, stores thread ID in `*thread` and returns 0.
  - On failure, no thread is created, and an error code is returned.
- **Common Errors:**
  - `EAGAIN`: Resource limits or thread max count exceeded.
  - `EINVAL`: Invalid attributes provided.
  - `EPERM`: Insufficient permissions for requested scheduling.
- **Notes:**
  - Newly created threads run concurrently with caller.
  - Attributes control stack size, scheduling, detach state, etc.

***

### pthread_exit()

- **Purpose:** Terminates the calling thread.
- **Prototype:**
  ```c
  void pthread_exit(void *value_ptr);
  ```
- **Parameters:**
  - `value_ptr`: Return value visible to other threads calling `pthread_join()`.
- **Behavior:**
  - Ends the calling thread without terminating the whole process.
  - Cleans up thread resources if detached, otherwise waits for `pthread_join()`.
- **Notes:**
  - Returning from thread start routine is equivalent to calling `pthread_exit()` with that value.
  - Should be used if a thread wants to terminate before the main thread or other threads.

***

### pthread_join()

- **Purpose:** Waits for a specified thread to terminate and optionally retrieves its return value.
- **Prototype:**
  ```c
  int pthread_join(pthread_t thread, void **retval);
  ```
- **Parameters:**
  - `thread`: Thread ID to join.
  - `retval`: Pointer to store thread's exit value (can be `NULL`).
- **Behavior:**
  - Blocks calling thread until `thread` terminates.
  - Collects termination status and return value.
  - Ensures thread resources are released.
- **Common Errors:**
  - `EINVAL`: Thread is not joinable or invalid.
  - `ESRCH`: No thread with ID `thread`.
  - `EDEADLK`: Deadlock detected joining self or circular join.
- **Notes:**
  - Used for synchronization and cleanup.
  - Detached threads cannot be joined.

***

### Example: Creating, Exiting, and Joining a Thread

```c
#include <pthread.h>
#include <stdio.h>

void *thread_func(void *arg) {
    int *num = (int *)arg;
    printf("Thread received number: %d\n", *num);
    pthread_exit((void *) (size_t)(*num * 2)); // Return double the number
}

int main() {
    pthread_t thread;
    int value = 10;
    void *ret_val;

    // Create thread
    if (pthread_create(&thread, NULL, thread_func, &value) != 0) {
        perror("pthread_create");
        return 1;
    }

    // Join thread and get return value
    if (pthread_join(thread, &ret_val) != 0) {
        perror("pthread_join");
        return 1;
    }

    printf("Thread returned: %ld\n", (long)ret_val);
    return 0;
}
```

***

### Dos and Don’ts

| Dos                                                        | Don’ts                                          |
|------------------------------------------------------------|------------------------------------------------|
| Always check return values of pthread_create, join, exit   | Don’t ignore errors or thread creation failure |
| Use pthread_join to synchronize and collect thread results | Don’t join detached threads or the same thread |
| Call pthread_exit (or return from thread function) properly| Don’t terminate main thread without cleanup    |
| Use appropriate attributes for thread creation             | Don’t modify attributes after thread creation  |
| Handle race conditions and ensure thread-safe programming  | Don’t share data unsynchronized between threads|

***

This detailed documentation covers the full usage, behavior, error handling, and best practices of the essential pthread functions `pthread_create()`, `pthread_exit()`, and `pthread_join()` to help in effective multithreaded programming.

