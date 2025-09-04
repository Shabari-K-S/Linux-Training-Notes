# Register Sets and Thread-Specific Data in Threads

***

### Theory

- **Register Sets** refer to the CPU registers that store the context of a thread, including:
  - Program Counter (PC) or Instruction Pointer (IP) – current executing instruction.
  - Stack Pointer (SP) – top of the thread’s stack.
  - General-purpose registers – for computation.
  - Floating point and SIMD registers – for specialized calculations.
- Each thread has its own **independent register set** capturing its CPU state so it can be suspended and resumed without interfering with other threads.
- The operating system or threading library saves/restores these registers during **context switches**.

***

### Thread-Specific Data (TSD)

- Threads may need to maintain data that is **local to each thread**, without sharing with others.
- **Thread-Specific Data (TSD)** provides an API to allocate and access such thread-local variables.
- TSD is managed via keys that each thread can associate with a value.
- POSIX Threads API provides these functions for TSD:
  - `pthread_key_create()`: Creates a key for thread-specific data.
  - `pthread_setspecific()`: Sets thread-specific data associated with a key.
  - `pthread_getspecific()`: Retrieves thread-specific data by key.
  - `pthread_key_delete()`: Deletes a key.
- TSD enables re-entrant code and thread-safe libraries by avoiding global variables.

***

### Example: Using Thread-Specific Data

```c
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>

pthread_key_t key;

void destructor(void *ptr) {
    free(ptr);
    printf("Thread-specific data destroyed\n");
}

void* thread_func(void *arg) {
    int *data = malloc(sizeof(int));
    *data = *((int*)arg);
    pthread_setspecific(key, data);

    int *retrieved = (int *) pthread_getspecific(key);
    printf("Thread %ld has data %d\n", (long)arg, *retrieved);

    return NULL;
}

int main() {
    pthread_t threads[2];
    pthread_key_create(&key, destructor);

    for (long i = 0; i < 2; i++) {
        pthread_create(&threads[i], NULL, thread_func, (void*)&i);
    }

    for (int i = 0; i < 2; i++) {
        pthread_join(threads[i], NULL);
    }

    pthread_key_delete(key);
    return 0;
}
```

***

### Dos and Don’ts

| Dos                                     | Don’ts                                        |
|----------------------------------------|-----------------------------------------------|
| Use thread-specific data for per-thread storage | Don’t use global variables without protection |
| Free thread-specific data in destructors | Don’t leak memory from thread-specific data   |
| Create keys once and reuse across threads | Don’t create excessive keys unnecessarily     |
| Use TSD to write reentrant and thread-safe code | Don’t access TSD without valid keys            |

***

### Summary

- Threads maintain their own **register sets** for independent execution contexts.
- **Thread-Specific Data (TSD)** allows threads to store and retrieve private data securely.
- TSD APIs support safe, modular, multithreaded programming, enabling clean data isolation.

***

This documentation provides an understanding of thread register context and thread-specific data mechanisms critical for robust and scalable multithreaded applications.
