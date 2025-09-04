# Condition Variables: Wait, Signal, and Broadcast – Complete Explanation

***

### Theory

- **Condition Variables** are synchronization primitives used in multithreading to allow threads to wait until a particular condition or event occurs.
- They work **in conjunction with mutexes** to provide safe waiting and signaling mechanisms.
- A thread can wait (sleep) on a condition variable, releasing an associated mutex atomically and suspending its execution.
- Another thread signals or broadcasts to the condition variable to **wake one or all waiting threads** respectively, which then re-acquire the mutex and continue.

***

### Core Operations

1. **Wait: `pthread_cond_wait()`**

- The calling thread must hold the mutex lock before calling.
- Atomically releases the mutex and suspends the thread until signaled.
- Upon wakeup, the mutex is automatically re-acquired.
- Usually called inside a loop that checks a predicate condition because implementations may have spurious wakeups.

2. **Signal: `pthread_cond_signal()`**

- Wakes up **one** thread waiting on the condition variable if any.
- Requires the signaling thread to hold the associated mutex to prevent race conditions.

3. **Broadcast: `pthread_cond_broadcast()`**

- Wakes up **all** threads waiting on the condition variable.
- Useful when a state change might unblock multiple threads.

***

### Important Notes on Usage

- Condition variables **do not have state themselves**; they simply queue waiting threads.
- The associated **mutex protects the shared data** representing the condition.
- The condition predicate must be re-checked after waking to ensure the condition is indeed met.
- Use a loop around `pthread_cond_wait()` to avoid false wakeups affecting correctness.

***

### Example Code: Producer-Consumer Using Condition Variables

```c
#include <pthread.h>
#include <stdio.h>
#include <unistd.h>

pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t cond = PTHREAD_COND_INITIALIZER;

int ready = 0;

void* consumer(void* arg) {
    pthread_mutex_lock(&mutex);
    while (ready == 0) {
        printf("Consumer waiting...\n");
        pthread_cond_wait(&cond, &mutex);  // Releases mutex and sleeps
    }
    printf("Consumer proceeding: ready = %d\n", ready);
    pthread_mutex_unlock(&mutex);
    return NULL;
}

void* producer(void* arg) {
    sleep(1); // Simulate work
    pthread_mutex_lock(&mutex);
    ready = 1;
    printf("Producer signaling condition\n");
    pthread_cond_signal(&cond);  // Wake one waiting thread
    pthread_mutex_unlock(&mutex);
    return NULL;
}

int main() {
    pthread_t prod, cons;

    pthread_create(&cons, NULL, consumer, NULL);
    pthread_create(&prod, NULL, producer, NULL);

    pthread_join(prod, NULL);
    pthread_join(cons, NULL);

    pthread_mutex_destroy(&mutex);
    pthread_cond_destroy(&cond);

    return 0;
}
```

***

### Dos and Don’ts

| Dos                                          | Don’ts                                          |
|----------------------------------------------|------------------------------------------------|
| Always hold the mutex lock before waiting or signaling | Don’t call `pthread_cond_wait()` without locking associated mutex |
| Use loops to test the condition predicate around wait | Don’t assume wakeup means condition is met     |
| Use broadcast when multiple waiting threads may proceed | Don’t signal in tight loops causing spurious wakeups |
| Properly initialize and destroy condition variables | Don’t forget to destroy condition variables and mutexes |
| Avoid holding mutexes longer than necessary  | Don’t perform heavy processing inside critical sections |

***

### Summary Table

| Operation          | Description                              | Mutex Requirement                |
|--------------------|------------------------------------------|---------------------------------|
| `pthread_cond_wait()`    | Wait atomically releases mutex and suspends thread | Must hold mutex before call      |
| `pthread_cond_signal()`  | Wake one waiting thread                       | Should hold associated mutex    |
| `pthread_cond_broadcast()`| Wake all waiting threads                      | Should hold associated mutex    |

***

This detailed documentation explains condition variables’ mechanisms for thread synchronization, illustrating how threads wait and signal efficiently with safety guarantees.

