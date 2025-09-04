# Introduction to Threads

***

### Definition of a Thread

- A **thread** is the smallest unit of execution within a process.
- It represents a single sequential flow of control within a program.
- Threads share the same address space and resources of the parent process but have their own program counter, stack, and registers.
- Sometimes called a **lightweight process** due to their lower overhead compared to full processes.

***

### Lightweight Process Concept

- Threads are often described as **lightweight processes** because:
  - They run within a process context.
  - They share most resources with sibling threads (memory, file descriptors).
  - Creation and context switching among threads is faster than processes.
- This design enables **concurrent execution** within a single process space, improving efficiency.

***

### Difference Between Processes and Threads

| Aspect                | Process                                    | Thread                                |
|-----------------------|--------------------------------------------|-------------------------------------|
| Memory                | Separate memory space                       | Shared memory within the process     |
| Resource sharing      | Independent resources and descriptors       | Shares resources with peer threads  |
| Creation & Termination | More expensive and slower                    | Lightweight and faster               |
| Context switching     | More overhead due to separate memory       | Less overhead, faster switching     |
| Communication         | Requires IPC mechanisms                      | Shares variables, easy communication |
| Fault isolation       | Fault in one process does not affect others | Fault can affect other threads       |
| Control               | Independent scheduling and execution         | Scheduled within process             |
| Data sharing          | Explicit data sharing required               | Implicit sharing; synchronization needed |

***

### Advantages of Threads over Processes

- **Faster creation and termination** due to shared resources.
- **Efficient communication** since threads share the same memory space.
- **Improved responsiveness** in user interfaces by parallelizing tasks.
- **Better resource utilization** via shared memory and reduced overhead.
- Enables **parallelism** on multi-core processors.

***

### Disadvantages of Threads over Processes

- **Increased complexity** of synchronization to avoid race conditions.
- One thread fault can **crash the entire process** since memory is shared.
- Debugging multi-threaded programs is often more difficult.
- **No protection** between threads within the same process.
- Overuse of threads can lead to **contention and resource exhaustion**.

***

### Example Code: Basic POSIX Thread Creation

```c
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>

void* thread_func(void *arg) {
    printf("Hello from thread! Arg: %d\n", *(int*)arg);
    return NULL;
}

int main() {
    pthread_t thread;
    int arg = 5;

    if (pthread_create(&thread, NULL, thread_func, &arg) != 0) {
        perror("pthread_create");
        return 1;
    }

    pthread_join(thread, NULL);
    printf("Thread finished\n");

    return 0;
}
```

***

### Dos and Don’ts

| Dos                                                | Don’ts                                               |
|----------------------------------------------------|-----------------------------------------------------|
| Use synchronization primitives (mutexes, semaphores) to protect shared data | Don’t ignore race conditions and data races          |
| Keep thread functions small and focused             | Avoid long-running blocking operations in threads    |
| Handle thread creation and termination errors       | Don’t assume threads always start or end successfully|
| Use thread-safe library functions                    | Avoid non-thread-safe APIs without protection        |
| Document shared data and thread interactions         | Don’t mix unsynchronized access to shared variables  |
| Avoid excessive thread creation for better performance | Don’t overload system with too many threads          |

***

This documentation provides a comprehensive introduction to threads, covering fundamental concepts, comparisons with processes, advantages, disadvantages, example usage, and best practices for robust multithreaded programming.

