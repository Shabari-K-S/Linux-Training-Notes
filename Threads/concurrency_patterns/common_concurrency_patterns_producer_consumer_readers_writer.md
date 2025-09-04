# Common Concurrency Patterns: Producer-Consumer and Readers-Writer – Detailed Explanation

***

### 1. Producer-Consumer Pattern

***

#### Theory

The **producer-consumer** pattern is a classic synchronization design where:

- **Producers** create or produce data items and place them into a shared buffer or queue.
- **Consumers** retrieve and process data items from this buffer.

Key challenges:

- Synchronizing access to the shared buffer.
- Handling buffer fullness (producers wait) and emptiness (consumers wait).
- Ensuring data consistency and avoiding race conditions.

***

#### Typical Synchronization Tools

- **Mutexes:** Protect the shared buffer and state.
- **Condition Variables or Semaphores:** Coordinate waiting and signaling between producers and consumers.

***

#### Example: Simplified Producer-Consumer (With Mutex and Condition Variables)

```c
#define BUFFER_SIZE 5
int buffer[BUFFER_SIZE];
int count = 0, in = 0, out = 0;

pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t not_full = PTHREAD_COND_INITIALIZER;
pthread_cond_t not_empty = PTHREAD_COND_INITIALIZER;

void* producer(void* arg) {
    int item;
    for (item = 0; item < 20; item++) {
        pthread_mutex_lock(&mutex);
        while (count == BUFFER_SIZE)
            pthread_cond_wait(&not_full, &mutex);

        buffer[in] = item;
        in = (in + 1) % BUFFER_SIZE;
        count++;

        pthread_cond_signal(&not_empty);
        pthread_mutex_unlock(&mutex);
    }
    return NULL;
}

void* consumer(void* arg) {
    int item;
    while (1) {
        pthread_mutex_lock(&mutex);
        while (count == 0)
            pthread_cond_wait(&not_empty, &mutex);

        item = buffer[out];
        out = (out + 1) % BUFFER_SIZE;
        count--;

        pthread_cond_signal(&not_full);
        pthread_mutex_unlock(&mutex);

        printf("Consumed: %d\n", item);
    }
    return NULL;
}
```

***

### 2. Readers-Writer Pattern

***

#### Theory

The **readers-writer** pattern is used when multiple threads either **read or write** shared data, with the goal to:

- Allow multiple readers to access simultaneously.
- Grant exclusive access to writers to maintain data consistency.
  
***

#### Types

- **Readers-preference:** Readers get priority, writers may starve.
- **Writers-preference:** Writers get priority, readers may starve.
- **Fair solution:** Balances between readers and writers.

***

#### Typical Synchronization Tools

- Multiple mutexes or read-write locks (`pthread_rwlock_t`).
- Condition variables to coordinate readers and writers.

***

#### Example Using POSIX Read-Write Lock

```c
pthread_rwlock_t rwlock = PTHREAD_RWLOCK_INITIALIZER;

void* reader(void* arg) {
    pthread_rwlock_rdlock(&rwlock);
    // Read shared data
    pthread_rwlock_unlock(&rwlock);
    return NULL;
}

void* writer(void* arg) {
    pthread_rwlock_wrlock(&rwlock);
    // Modify shared data
    pthread_rwlock_unlock(&rwlock);
    return NULL;
}
```

***

### Dos and Don’ts

| Dos                                            | Don’ts                                        |
|------------------------------------------------|-----------------------------------------------|
| Use condition variables or semaphores for wait/signal coordination | Don’t busy wait on buffer or flags           |
| Protect shared buffer indices and counters with mutex | Don’t access shared buffer without locking    |
| Use read-write locks to optimize read-heavy workloads | Avoid writer starvation with unfair scheduling|
| Keep critical sections small                    | Don’t hold locks while performing long tasks  |

***

### Summary

The producer-consumer and readers-writer patterns are foundational concurrency designs to coordinate safe and efficient shared data access. Using synchronization primitives properly helps avoid race conditions, deadlocks, and inefficiencies.

***

This documentation offers fundamental patterns, code examples, and best practices to build robust multithreaded applications.
