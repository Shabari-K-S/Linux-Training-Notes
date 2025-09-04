# Thread Attributes and Customization (pthread_attr_t)

***

### Theory

- The `pthread_attr_t` structure holds **attributes** used to customize new thread creation in the POSIX Threads (pthreads) library.
- It is designed as an **opaque data type**, meaning direct access to its members is discouraged; instead, specific API functions must be used.
- Attributes influence thread characteristics like **detach state**, **stack size**, **scheduling policy and parameters**, and **inheritance behavior**.
- Using `pthread_attr_t` allows developers to optimize threads for performance, resource usage, and requirements in concurrent applications.
- If `pthread_create()` is called with a `NULL` attr, the thread is created with default attributes (joinable, default stack size, etc.).

***

### Key Attributes and Their Functions

| Attribute          | Description                                             | Set/Get Functions                         |
|--------------------|---------------------------------------------------------|-------------------------------------------|
| Detach State       | Whether thread is joinable or detached                   | `pthread_attr_setdetachstate()`, `pthread_attr_getdetachstate()` |
| Stack Size         | Size of the thread's stack                               | `pthread_attr_setstacksize()`, `pthread_attr_getstacksize()`     |
| Stack Address      | Where to locate the thread’s stack                       | `pthread_attr_setstack()`, `pthread_attr_getstack()`             |
| Scheduling Policy  | Thread scheduling algorithm (e.g., SCHED_FIFO, SCHED_RR) | `pthread_attr_setschedpolicy()`, `pthread_attr_getschedpolicy()` |
| Scheduling Param   | Scheduling parameters (priority, etc.)                   | `pthread_attr_setschedparam()`, `pthread_attr_getschedparam()`   |
| Inherit Scheduler  | Whether thread inherits parent’s scheduling or uses explicit| `pthread_attr_setinheritsched()`, `pthread_attr_getinheritsched()` |
| Scope              | Thread contention scope (process or system-wide)         | `pthread_attr_setscope()`, `pthread_attr_getscope()`             |
| Guard Size         | Size of the guard area at stack end to catch overflow     | `pthread_attr_setguardsize()`, `pthread_attr_getguardsize()`     |

***

### Usage Pattern

1. Declare and initialize a `pthread_attr_t` structure using `pthread_attr_init()`.
2. Set attributes using the provided setter functions.
3. Pass the attribute object to `pthread_create()`.
4. Optionally destroy the attribute object using `pthread_attr_destroy()` to free resources.

***

### Example Code: Customizing Thread Attributes

```c
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>

void *thread_func(void *arg) {
    printf("Hello from custom attribute thread!\n");
    return NULL;
}

int main() {
    pthread_t thread;
    pthread_attr_t attr;

    // Initialize attribute object
    if (pthread_attr_init(&attr) != 0) {
        perror("pthread_attr_init");
        return EXIT_FAILURE;
    }

    // Set thread as detached
    if (pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_DETACHED) != 0) {
        perror("pthread_attr_setdetachstate");
        return EXIT_FAILURE;
    }

    // Set custom stack size (1 MB)
    if (pthread_attr_setstacksize(&attr, 1024 * 1024) != 0) {
        perror("pthread_attr_setstacksize");
        return EXIT_FAILURE;
    }

    // Create thread with custom attributes
    if (pthread_create(&thread, &attr, thread_func, NULL) != 0) {
        perror("pthread_create");
        return EXIT_FAILURE;
    }

    // Destroy attribute object
    pthread_attr_destroy(&attr);

    // Since thread is detached, no join
    // Sleep or wait as needed (for example only)
    pthread_exit(NULL);
}
```

***

### Dos and Don’ts

| Dos                                                        | Don’ts                                                 |
|------------------------------------------------------------|--------------------------------------------------------|
| Always initialize attribute object with `pthread_attr_init()` | Don’t use uninitialized `pthread_attr_t` objects       |
| Use setter/getter functions to modify/access attributes    | Don’t modify `pthread_attr_t` members directly         |
| Destroy attributes after use with `pthread_attr_destroy()`  | Don’t leak resources by skipping attribute destruction |
| Set detach state to control thread joinability             | Don’t join detached threads                             |
| Set stack size adequately especially for deep recursions or large locals | Don’t assume default stack size is enough in all cases |
| Use attributes to specify scheduling policies if needed     | Don’t make assumptions about default scheduling        |

***

### Summary Table

| Attribute          | Purpose                                      | Default Value            |
|--------------------|----------------------------------------------|--------------------------|
| Detach State       | Joinable or detached thread                   | Joinable (`PTHREAD_CREATE_JOINABLE`) |
| Stack Size         | Thread stack memory size                       | System default (~2MB)    |
| Scheduling Policy  | Thread scheduling algorithm                    | System default (SCHED_OTHER) |
| Scheduling Param   | Priority and scheduling parameters             | Default priority         |
| Inherit Scheduler  | Whether to inherit parent's scheduler attributes| `PTHREAD_INHERIT_SCHED` |
| Scope              | Thread contention domain (system/process)      | System or process default |

***

This documentation offers a comprehensive overview of pthread thread attribute customization, enabling fine control over thread creation parameters for efficient, reliable multithreading.
