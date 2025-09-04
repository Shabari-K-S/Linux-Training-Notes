# Thread States and Lifecycle: Complete Documentation

***

### Theory

Threads, as independent flows of execution within a process, progress through a series of well-defined states from creation to termination. Understanding these states helps in managing concurrency and synchronization correctly.

Typical thread states include:

1. **New (Created)**
   - Thread has been created but has not started execution.
   - The thread control block and stack are allocated, but the thread's start function has not yet been invoked.

2. **Runnable (Ready)**
   - Thread is ready to run and waiting for CPU time.
   - It has all resources needed and is queued by the scheduler.

3. **Running**
   - Thread is actively executing on a CPU core.
   - The scheduler dispatches the thread for execution.

4. **Blocked/Waiting (Non-runnable)**
   - Thread is waiting for an event or resource: I/O completion, mutex, condition variable, etc.
   - Not eligible for CPU scheduling until the condition is met.

5. **Terminated (Dead)**
   - Thread has finished execution either normally (return or `pthread_exit`) or abnormally (cancellation).
   - Resources held by the thread can be released; the thread can no longer run.

***

### State Transitions

- **New → Runnable:** After `pthread_create()` completes and the thread is ready to be scheduled.
- **Runnable → Running:** Scheduler selects the thread to run on CPU.
- **Running → Blocked:** Thread waits for a resource or synchronization object.
- **Blocked → Runnable:** Event/resource becomes available.
- **Running → Terminated:** Thread finishes execution.
- **Runnable → Terminated:** Can happen if thread is cancelled before dispatch.

***

### Diagrammatic View (Conceptual)

```
[New]
   ↓
[Runnable] ↔ [Running]
   ↑           ↓
[Blocked]    [Terminated]
```

***

### Example: Threads Lifecycle via POSIX Pthreads

- When you call `pthread_create()`, a thread moves to **Runnable**.
- Once scheduled, it moves to **Running**.
- If the thread calls `pthread_mutex_lock()` and mutex unavailable, it moves to **Blocked**.
- After acquiring the lock, it moves back to **Runnable** → **Running**.
- Upon completion or `pthread_exit()`, moves to **Terminated**.

***

### Dos and Don’ts

| Dos                                                      | Don’ts                                         |
|----------------------------------------------------------|------------------------------------------------|
| Use thread synchronization primitives to avoid deadlocks | Don’t let threads remain blocked indefinitely   |
| Check thread states when debugging concurrency issues     | Don’t assume thread runs immediately after creation |
| Properly join or detach threads to handle termination     | Don’t ignore terminated thread resource cleanup |
| Handle cancellation and interrupt safely                   | Don’t abruptly kill threads without cleanup    |

***

### Summary Table

| State       | Description                                       | Transition Condition                                  |
|-------------|-------------------------------------------------|-----------------------------------------------------|
| New         | Thread created but not started                    | After `pthread_create()` returns                      |
| Runnable    | Ready to run, waiting for CPU                     | Scheduled by OS                                      |
| Running     | Actively executing                                | When CPU assigned                                    |
| Blocked     | Waiting for resource or event                      | Waiting for sync objects, I/O                         |
| Terminated  | Finished execution                                | Thread exits or cancelled                            |

***

This explanation outlines the thread lifecycle critical for designing responsive, safe, and efficient multithreaded applications. Understanding these states helps in synchronization, performance tuning, and debugging.
