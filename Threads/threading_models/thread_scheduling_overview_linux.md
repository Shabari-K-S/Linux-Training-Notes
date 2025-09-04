# Thread Scheduling Overview in Linux: In-Depth Explanation

***

### Theory

Linux uses a powerful and flexible **thread scheduling system** that controls the execution order and CPU time allocation of threads (including processes, which are kernel threads in Linux). The scheduling mechanism ensures fairness, responsiveness, and adherence to priorities.

Linux treats threads and processes uniformly as **tasks**, and thus the scheduler schedules all tasks.

***

### Linux Scheduling Policies

Linux supports multiple scheduling policies classified into **normal (time-sharing)** and **real-time**:

1. **SCHED_OTHER (Default Time-Sharing)**
   - Used for normal, non-real-time tasks.
   - Implements a dynamic priority-based scheduler.
   - CPU time is divided into time slices (quantum).
   - Tasks with higher priority get longer or more frequent time slices.
   - Uses a **Completely Fair Scheduler (CFS)** since Linux kernel 2.6.23 for fair CPU sharing.

2. **SCHED_FIFO (First In, First Out)**
   - Real-time scheduling policy.
   - Fixed priority scheduling without time slicing.
   - Highest priority thread preempts lower priority ones.
   - A thread runs until it blocks, voluntarily yields, or a higher priority arrives.
   - No time slice expiration.

3. **SCHED_RR (Round Robin)**
   - Real-time scheduling with time slicing.
   - Threads at the same priority level get equal time slices in a cyclic manner.
   - Allows preemption by higher priority tasks.
   - Supports fair distribution among same-priority real-time tasks.

4. **SCHED_DEADLINE**
   - Real-time scheduling based on task deadlines.
   - Uses the Global Earliest Deadline First algorithm.
   - Ensures time-critical tasks complete within specified deadlines.

***

### Scheduling Mechanics

- The scheduler maintains **runqueues** for each CPU that contain runnable tasks.
- Each task has a **priority** and **runtime statistics** that affect scheduling.
- The **Completely Fair Scheduler (CFS)** uses red-black trees for runqueue management to ensure fair CPU time distribution.
- Linux assigns **dynamic priorities**, adjusting based on niceness values and past CPU usage.
- Preemption and wakeup events trigger scheduler decisions to switch threads.

***

### Thread Priority and Niceness

- Each thread has a **static priority**.
- Niceness (`nice` value) influences priority for `SCHED_OTHER`.
- Real-time priorities range from 1 (lowest) to 99 (highest).
- The kernel enforces priority rules where real-time threads execute before normal threads.

***

### User Interface: Key System Calls and APIs

- `sched_setscheduler()`: Set scheduling policy and priority.
- `sched_getscheduler()`: Get current policy.
- `sched_setparam()`: Set thread priority.
- `sched_getparam()`: Get thread priority.
- `sched_yield()`: Voluntarily yield CPU.
- `nice()`: Set niceness value (affects priority of non-real-time threads).

***

### Example: Setting Real-Time Priority with pthreads

```c
#include <pthread.h>
#include <sched.h>
#include <stdio.h>

void* rt_thread(void* arg) {
    printf("Real-time thread running\n");
    // Real-time work
    return NULL;
}

int main() {
    pthread_t thread;
    struct sched_param param;
    param.sched_priority = 50;

    pthread_attr_t attr;
    pthread_attr_init(&attr);
    pthread_attr_setschedpolicy(&attr, SCHED_FIFO);
    pthread_attr_setschedparam(&attr, &param);
    pthread_attr_setinheritsched(&attr, PTHREAD_EXPLICIT_SCHED);

    if (pthread_create(&thread, &attr, rt_thread, NULL) != 0) {
        perror("pthread_create");
        return 1;
    }

    pthread_join(thread, NULL);
    pthread_attr_destroy(&attr);
    return 0;
}
```

***

### Dos and Don’ts

| Dos                                              | Don’ts                                          |
|--------------------------------------------------|-------------------------------------------------|
| Assign priorities carefully to avoid starvation   | Don’t assign all threads high real-time priority|
| Use `sched_yield()` to improve responsiveness    | Avoid busy waiting instead of yielding          |
| Understand kernel scheduling policies before tuning | Don’t blindly change priorities without understanding impact |
| Use real-time scheduling only for critical threads| Don’t rely on real-time scheduling for regular tasks |

***

### Summary Table

| Scheduling Policy | Description                   | Use Case                     |
|-------------------|-------------------------------|------------------------------|
| SCHED_OTHER       | Normal time-sharing scheduler | General interactive/non-real-time tasks |
| SCHED_FIFO        | Real-time static priority     | Critical tasks needing immediate CPU |
| SCHED_RR          | Real-time round-robin         | Multiple equal priority real-time tasks |
| SCHED_DEADLINE    | Deadline based real-time      | Time-critical scheduling with deadlines |

***

This documentation provides a rich overview of Linux’s flexible thread scheduling framework, empowering developers to leverage priorities and policies carefully for optimal performance and responsiveness.

