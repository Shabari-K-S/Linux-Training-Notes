# Thread Memory Layout: Shared Stack and Private Stack

***

### Theory

- In a multithreaded program, **threads share the same process address space**, including:
  - Code segment
  - Data segment (global/static variables)
  - Heap segment (dynamically allocated memory)
- Each **thread has its own private stack**, which holds:
  - Local (automatic) variables
  - Function call return addresses
  - Saved registers and context
- The **private stack** is essential for thread-local execution context and function call management.
- Local variables and function parameters are stored on the private stack, isolating thread execution.
- Despite sharing the process heap and data, stacks are **separate to avoid collision and maintain thread-specific state**.
- Threads can also share other resources like file descriptors.
- The stack size for threads can be customized at creation (e.g., via `pthread_attr_setstacksize()`).

***

### Shared vs Private Memory Areas

| Memory Area         | Sharing                         | Description                         |
|---------------------|--------------------------------|-----------------------------------|
| Code Segment        | Shared                         | Read-only program instructions    |
| Data Segment        | Shared                         | Global and static variables        |
| Heap                | Shared                         | Dynamically allocated memory       |
| Stack               | Private (per thread)           | Local variables and function frames|

***

### Diagrammatic Concept

```
+--------------------------------------+
| Shared Memory: Code, Data, Heap      |
|------------------------------------- |
|                                      |
|  Thread 1 Stack (Private)            |
|  Thread 2 Stack (Private)            |
|  Thread 3 Stack (Private)            |
+--------------------------------------+
```

***

### Example: Thread Local Stack Illustration (POSIX)

```c
#include <pthread.h>
#include <stdio.h>

void* thread_func(void* arg) {
    int local_var = 42;         // Stored on this thread’s private stack
    printf("Thread %ld: local_var=%d\n", (long)arg, local_var);
    return NULL;
}

int main() {
    pthread_t threads[3];

    for (long i = 0; i < 3; i++) {
        pthread_create(&threads[i], NULL, thread_func, (void*)i);
    }

    for (int i = 0; i < 3; i++) {
        pthread_join(threads[i], NULL);
    }
    return 0;
}
```

***

### Dos and Don’ts

| Dos                                            | Don’ts                                       |
|------------------------------------------------|----------------------------------------------|
| Allocate large thread-local data on the stack carefully | Don’t assume unlimited stack size            |
| Set appropriate thread stack size using attributes   | Avoid stack overflow via excessive recursion |
| Use shared data structures carefully with synchronization | Don’t use local stack variables across threads|
| Understand stacks grow downward (usually)           | Don’t let threads share stack memory          |

***

This documentation clarifies thread memory layout, emphasizing the importance of private stacks for thread-local execution while sharing process memory, vital for safe and effective multithreaded programming.

Further exploration of stack overflows, stack guards, or thread-local storage can be provided upon request.

