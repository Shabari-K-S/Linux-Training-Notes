# Condition Variable Example: Detailed Explanation with Code

***

### Theory

A **condition variable** is a synchronization primitive used to **block one or more threads until a particular condition becomes true**. It works with an associated mutex to protect shared data representing the condition.

- Threads wait on a condition by calling `pthread_cond_wait()`, which atomically releases the mutex and suspends the thread.
- When another thread changes the condition, it signals waiting thread(s) via `pthread_cond_signal()` (wake one) or `pthread_cond_broadcast()` (wake all).
- Upon waking, waiting threads reacquire the mutex before proceeding, ensuring safe access to shared resources.
- Typically, `pthread_cond_wait()` is called inside a loop that tests the condition to handle spurious wakeups safely.

***

### Example Code: Producer-Consumer Style with Condition Variable

```c
#include <pthread.h>
#include <stdio.h>
#include <unistd.h>

pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t cond = PTHREAD_COND_INITIALIZER;

int ready = 0;

void* consumer(void* arg) {
    pthread_mutex_lock(&mutex);
    while (ready == 0) {               // Loop to check condition predicate
        printf("Consumer waiting...\n");
        pthread_cond_wait(&cond, &mutex); // Atomically release mutex and wait
    }
    printf("Consumer proceeding, ready = %d\n", ready);
    pthread_mutex_unlock(&mutex);
    return NULL;
}

void* producer(void* arg) {
    sleep(1);                         // Simulate work
    pthread_mutex_lock(&mutex);
    ready = 1;
    printf("Producer signaling condition\n");
    pthread_cond_signal(&cond);       // Signal consumer to wake up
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

### Explanation

- The **consumer** thread locks the mutex and checks if the condition `ready` is set.
- If not set, it calls `pthread_cond_wait()`, which releases the mutex and waits.
- The **producer** thread sets `ready` to 1 and signals the condition variable.
- Signaling wakes the consumer, which reacquires the mutex and proceeds safely.
- Mutex and condition variable are destroyed after use to release resources.

***

### Dos and Don’ts

| Dos                                                | Don’ts                                             |
|----------------------------------------------------|---------------------------------------------------|
| Always hold the mutex before calling `pthread_cond_wait` or `pthread_cond_signal` | Don’t call `pthread_cond_wait` without locking mutex |
| Use a loop to check condition predicate around `pthread_cond_wait` | Don’t assume wakeup means condition is met       |
| Destroy mutex and condition variables after use    | Don’t forget to clean up synchronization objects  |
| Avoid long work inside critical sections            | Don’t signal condition variable without holding mutex |

***

### Summary

This example demonstrates using condition variables to coordinate thread activity safely and efficiently, avoiding busy-waiting and enabling threads to sleep until a condition changes.

***

For more sophisticated synchronization patterns or timed waits, additional examples can be provided.Filename: **condition_variable_example.md**

***

## Condition Variable Example: Detailed Explanation with Code

***

### Theory

A **condition variable** is a synchronization primitive used to **block one or more threads until a particular condition becomes true**. It works with an associated mutex to protect shared data representing the condition.

- Threads wait on a condition by calling `pthread_cond_wait()`, which atomically releases the mutex and suspends the thread.
- When another thread changes the condition, it signals waiting thread(s) via `pthread_cond_signal()` (wake one) or `pthread_cond_broadcast()` (wake all).
- Upon waking, waiting threads reacquire the mutex before proceeding, ensuring safe access to shared resources.
- Typically, `pthread_cond_wait()` is called inside a loop that tests the condition to handle spurious wakeups safely.

***

### Example Code: Producer-Consumer Style with Condition Variable

```c
#include <pthread.h>
#include <stdio.h>
#include <unistd.h>

pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t cond = PTHREAD_COND_INITIALIZER;

int ready = 0;

void* consumer(void* arg) {
    pthread_mutex_lock(&mutex);
    while (ready == 0) {               // Loop to check condition predicate
        printf("Consumer waiting...\n");
        pthread_cond_wait(&cond, &mutex); // Atomically release mutex and wait
    }
    printf("Consumer proceeding, ready = %d\n", ready);
    pthread_mutex_unlock(&mutex);
    return NULL;
}

void* producer(void* arg) {
    sleep(1);                         // Simulate work
    pthread_mutex_lock(&mutex);
    ready = 1;
    printf("Producer signaling condition\n");
    pthread_cond_signal(&cond);       // Signal consumer to wake up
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

### Explanation

- The **consumer** thread locks the mutex and checks if the condition `ready` is set.
- If not set, it calls `pthread_cond_wait()`, which releases the mutex and waits.
- The **producer** thread sets `ready` to 1 and signals the condition variable.
- Signaling wakes the consumer, which reacquires the mutex and proceeds safely.
- Mutex and condition variable are destroyed after use to release resources.

***

### Dos and Don’ts

| Dos                                                | Don’ts                                             |
|----------------------------------------------------|---------------------------------------------------|
| Always hold the mutex before calling `pthread_cond_wait` or `pthread_cond_signal` | Don’t call `pthread_cond_wait` without locking mutex |
| Use a loop to check condition predicate around `pthread_cond_wait` | Don’t assume wakeup means condition is met       |
| Destroy mutex and condition variables after use    | Don’t forget to clean up synchronization objects  |
| Avoid long work inside critical sections            | Don’t signal condition variable without holding mutex |

***

### Summary

This example demonstrates using condition variables to coordinate thread activity safely and efficiently, avoiding busy-waiting and enabling threads to sleep until a condition changes.
