# Child and Parent Processes in Linux, Linux Startup, init, and Orphan Processes

## 1. Child and Parent Processes

### Definition:
- **Parent Process:** The process that creates another process.
- **Child Process:** The process created by a parent process.

### How they are created:
- Created using the `fork()` system call.
- The `fork()` function creates an exact copy of the parent process.
- After `fork()`, both parent and child continue executing independently.

### Key Points:
- The parent process receives the PID of the child.
- The child process receives 0 from `fork()`.
- Parent and child have separate memory spaces.
- Parent can wait for the child's termination using `wait()` or `waitpid()`.

***

## 2. Linux Startup and init Process

### Linux Startup:
- On boot, the Linux kernel is loaded and initialized.
- The kernel then starts the **`init`** process, which has PID 1.
- `init` is the first user-space process and the ancestor of all other processes.
  
### init Process:
- Responsible for starting system services and daemons.
- Manages system runlevels or targets (with `systemd` or legacy SysVinit).
- Controls starting and stopping system processes during boot and shutdown.
- Always runs as long as the system is up.
  
Modern Linux uses `systemd` as its init system, but the concept is the same.

***

## 3. Orphan Process

### What is an Orphan Process?
- A process whose parent has terminated or exited.
- Orphan processes are automatically **adopted by the init process** (PID 1).
- `init` then becomes their new parent and ensures proper cleanup when they finish.

### Why Orphan Processes Matter:
- Prevents processes from running without supervision.
- Helps manage resource cleanup (prevents zombie processes).

***

## Summary Table

| Term              | Description                                                    |
|-------------------|----------------------------------------------------------------|
| Parent Process    | Creates child process via `fork()`                             |
| Child Process     | Created process from parent process                            |
| Linux Startup     | Kernel loads, then starts `init` process (PID 1)              |
| init Process      | First user process, manages system services                    |
| Orphan Process    | Child process whose parent exited; adopted by `init`           |

***

This structure ensures proper process management and system stability in Linux.

