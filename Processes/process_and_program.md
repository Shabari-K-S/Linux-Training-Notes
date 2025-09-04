# Program and Process

## What is a Program?

- A **program** is a static set of instructions written to perform a specific task.
- It is a **passive entity** residing in secondary storage (like a file on a disk).
- A program alone does **not** do anything until it is executed.
- Example: An executable file like `chrome.exe` or a script file.
- It *contains* instructions but no state or resources.

**Key points:**
- Stored on disk, does not consume CPU or memory while idle.
- Exists indefinitely until deleted.
- Static and inert.

***

## What is a Process?

- A **process** is the **active execution** of a program.
- It is a **dynamic entity** loaded into main memory and scheduled for execution by the CPU.
- A process contains:
  - Program code.
  - Program counter (pointing to next instruction).
  - Data, stack, heap.
  - System resources (CPU time, memory, I/O handles).
- Example: When you open a browser, that running instance is a process.

**Key points:**
- Created when a program starts running.
- Has a limited lifespan - begins execution and terminates when task completes.
- Requires and manages system resources.
- Multiple processes can run the same program concurrently with their own states.

***

## Comparison Table

| Aspect             | Program                          | Process                         |
|--------------------|---------------------------------|--------------------------------|
| Nature             | Static, passive                 | Dynamic, active                |
| Location           | Secondary storage (disk)         | Main memory (RAM)              |
| Action             | Set of instructions (code)       | Instance of executing program  |
| Lifespan           | Exists until deleted             | Exists during execution only   |
| Resource usage     | Uses minimal resources           | Uses CPU, memory, I/O          |
| State              | No runtime state                 | Maintains execution state      |
| Multiplicity       | One copy (file)                  | Multiple concurrent instances  |
| Control block      | None                           | Has Process Control Block (PCB)|

***

## Simple Analogy

- **Program** = Recipe saved in a book.
- **Process** = Chef actively cooking using the recipe.

## Diagram 

```er-diagram

+---------+       fork/exec      +--------+
|  New    | -------------------> |  Ready |
+---------+                      +--------+
     |                              |
     | exit                        dispatch
     v                              v
+----------+        run           +---------+
| Terminated| <------------------ | Running |
+----------+                     +---------+
                                      |
                                      | waits for I/O or event
                                      v
                                 +---------+
                                 | Waiting |
                                 +---------+
                                      |
                      I/O complete   |
                      or event       v
                                +--------+
                                |  Ready |
                                +--------+
```



***

# Process Table

- The **Process Table** is a data structure maintained by the operating system to keep track of **all active processes** in the system.
- It contains an entry for each process, usually implemented as an **array or list of PCBs (Process Control Blocks)**.
- The OS uses the process table to manage, schedule, and control processes efficiently.
- As new processes are created (e.g., via `fork()`), new entries are added to this table.
- When processes terminate, their entries are removed.

***

## Process Control Block (PCB)

- The PCB is a **data structure** that stores all the relevant information about a specific process.
- Every process has one PCB, and entries in the process table point to these PCBs.

### Information Stored in a PCB

| Data Item             | Description                                         |
|-----------------------|-----------------------------------------------------|
| **Process ID (PID)**  | Unique identifier for the process                    |
| **Process State**     | Current state (e.g., running, waiting, ready)       |
| **Program Counter**   | Address of the next instruction to execute           |
| **CPU Registers**     | Contents of all CPU registers when process is not running |
| **Memory Management Info** | Details about memory allocated (page tables, limits) |
| **Scheduling Info**   | Priority, CPU usage, time slices                      |
| **I/O Status Info**   | Open files, pending I/O operations                    |
| **Accounting Info**   | CPU time used, start time, user ID                    |
| **Pointers**          | Links to parent process, child processes, or other structures |

### Role of PCB

- Allows the OS to **save and restore process context** during context switches.
- Maintains **process-related information** that is crucial for scheduling and execution.
- Helps in managing process resources, synchronization, and communication.

***

## How Process Table and PCB Work Together

- The **process table** holds the PCBs for all active processes.
- The OS scheduler uses the process table entries to know what processes exist, their states, and to decide which process to run next.
- During a context switch, the OS saves the current CPU state into the PCB of the outgoing process and loads the CPU state from the PCB of the incoming process.
- This mechanism ensures smooth multitasking and resource sharing.

***

## Diagram

```text 
+---------------------------+
|        Process Table      |   
|---------------------------|
| PCB for Process 1         | ---> +-----------------------+
| PCB for Process 2         |      | Process Control Block |
| PCB for Process 3         |      |-----------------------|
| ...                       |      | Process ID (PID)      |
| PCB for Process N         |      | Process State         |
+---------------------------+      | Program Counter (PC)  |
                                   | CPU Registers         |
                                   | Memory Limits         |
                                   | Scheduling Info       |
                                   | Open File List        |
                                   | I/O Status            |
                                   +-----------------------+

```

## Summary

| Concept           | Description                                |
|-------------------|--------------------------------------------|
| Process Table     | OS-maintained list of all active PCBs       |
| Process Control Block | Data structure with process execution details |
| Key Usage         | Scheduling, context switching, resource management |

***

This is fundamental to how operating systems manage multiple processes effectively, ensuring fairness, security, and efficient CPU utilization.

If you want, I can provide a detailed structure of PCB or examples of process states and transitions.

