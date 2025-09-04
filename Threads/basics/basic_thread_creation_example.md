# Basic Thread Creation Example: Detailed Explanation

***

### Theory

Creating threads is a fundamental task in multithreaded programming, enabling concurrent execution within a process. In POSIX-compliant systems, the `pthread` library provides APIs to create and manage threads.

A thread is created by:

- Defining a thread function with the signature `void *function(void *arg)`.
- Calling `pthread_create()` with a thread identifier pointer, optional attributes, the thread function, and an argument to pass to the function.

The new thread starts by executing the thread function concurrently with the creating thread.

***

### Minimal Example Code

```c
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>

void* thread_function(void* arg) {
    int *num = (int*)arg;
    printf("Hello from thread! Received value: %d\n", *num);
    return NULL;
}

int main() {
    pthread_t thread;
    int arg = 42;

    // Create thread
    int result = pthread_create(&thread, NULL, thread_function, &arg);
    if (result != 0) {
        perror("Thread creation failed");
        return EXIT_FAILURE;
    }

    // Wait for thread to finish
    pthread_join(thread, NULL);

    printf("Thread has finished execution\n");
    return EXIT_SUCCESS;
}
```

### Explanation

- `pthread_create()` creates a new thread that runs `thread_function`.
- The thread receives a pointer to `arg` (value 42).
- `pthread_join()` makes the main thread wait for the created thread to finish before continuing.
- Proper error checking ensures robust code.

***

### Dos and Don’ts

| Dos                                        | Don’ts                          |
|--------------------------------------------|--------------------------------|
| Check return values from pthread functions | Don’t ignore thread errors     |
| Join threads if you need to wait for them  | Don’t let threads run unmanaged |
| Pass valid pointer argument or data        | Don’t pass local stack addresses that go out of scope |

***

### Summary

This example demonstrates the simplest programmatic steps to create and join a thread using POSIX threads, forming the foundation for building more complex concurrent programs.

