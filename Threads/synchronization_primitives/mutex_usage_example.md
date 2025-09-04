# Mutex Usage Example: Detailed Explanation

***

### Theory

A **mutex (mutual exclusion)** is a synchronization primitive used to protect shared resources from concurrent access, preventing race conditions. Only one thread can hold the mutex lock at a time, ensuring exclusive access to the critical section.

***

### Simple Example Code with Mutex

```c
#include <pthread.h>
#include <stdio.h>

int shared_counter = 0;
pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;

void* increment(void* arg) {
    for (int i = 0; i < 100000; i++) {
        pthread_mutex_lock(&lock);   // Enter critical section
        shared_counter++;             // Protect shared resource
        pthread_mutex_unlock(&lock); // Exit critical section
    }
    return NULL;
}

int main() {
    pthread_t t1, t2;

    pthread_create(&t1, NULL, increment, NULL);
    pthread_create(&t2, NULL, increment, NULL);

    pthread_join(t1, NULL);
    pthread_join(t2, NULL);

    printf("Final counter value: %d\n", shared_counter); // Expected: 200000

    pthread_mutex_destroy(&lock);
    return 0;
}
```

***

### Explanation

- The global variable `shared_counter` is accessed by two threads incrementing it concurrently.
- Without the mutex (`lock`), increments can be lost due to race conditions.
- `pthread_mutex_lock()` acquires the lock before modifying the shared variable.
- `pthread_mutex_unlock()` releases the lock, allowing other threads to access.
- The mutex ensures **serial access** to `shared_counter`, preventing race conditions.
- `pthread_mutex_destroy()` cleans up the mutex when no longer needed.

***

### Dos and Don’ts

| Dos                                          | Don’ts                                              |
|----------------------------------------------|----------------------------------------------------|
| Always initialize mutex before use           | Don’t access shared resources without mutex        |
| Lock mutex before critical section           | Don’t unlock mutex from thread that didn’t lock it |
| Unlock mutex promptly to reduce blocking time | Don’t hold mutex during long blocking operations    |
| Destroy mutex once it’s no longer needed     | Don’t destroy mutex while held or in use            |

***

### Summary

This practical example shows how mutexes protect shared variables to ensure thread-safe increments, a foundational concurrency control technique in multithreaded programming.
