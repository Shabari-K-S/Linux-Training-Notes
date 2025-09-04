# Communication, Signals, Synchronization.

## communication

```text 
communication
├── data transfer
│   ├── byte stream
│   │   ├── pipe
│   │   ├── FIFO
│   │   └── stream socket
│   ├── pseudoterminal
│   └── message
│       ├── System V message queue
│       ├── POSIX message queue
│       └── datagram socket
└── shared memory
    ├── System V shared memory
    ├── POSIX shared memory
    └── memory mapping
        ├── anonymous mapping
        └── mapped file
```


### data transfer

#### byte stream

- **pipe**: A unidirectional channel used for communication between related processes, typically between a parent and its child. Data written at one end can be read from the other, enabling byte stream transfer between processes.[2][7]
- **FIFO**: Also known as a named pipe, this operates similarly to a pipe but can be used for communication between unrelated processes. FIFOs exist as filesystem objects.[7][2]
- **stream socket**: Sockets provide two-way (bidirectional) byte stream communication and can be used for communication across networks or between unrelated processes on the same machine. Stream sockets typically use TCP for reliable data transfer.[3][2]
- **pseudoterminal**: A special pair of character devices that provide a terminal interface for processes, allowing programs to communicate as if they were interacting through a terminal.[4]

#### message

- **System V message queue**: An IPC mechanism that enables processes to send and receive messages using a queue maintained by the operating system. Messages can be prioritized by type, and operations are subject to access control.[1][8]
- **POSIX message queue**: Similar to System V message queues but provide a more modern and standard interface, with additional features like notification (via signals) when messages are available.[1][2]
- **datagram socket**: Sockets that deliver discrete packets (datagrams), usually using UDP, for communication that does not require reliable delivery or order guarantees.[2][4]

### shared memory

- **System V shared memory**: Allows multiple processes to map a segment of physical memory into their address space for high-speed data sharing. Synchronization is required, typically using semaphores.[6][3][1]
- **POSIX shared memory**: Provides a standardized, portable API for shared memory segments, often easier to use than System V. Access control and synchronization (again, typically with semaphores) are crucial.[3][2]
- **memory mapping**
  - **anonymous mapping**: Allocates memory space not backed by any file, shared directly among processes (can be used for inter-process data sharing when combined with fork).[6]
  - **mapped file**: A section of a file is mapped into process memory, making file data available as if it were a region of memory. Can be shared among processes for efficient data exchange.[2][6]

***

## signal

```text 
signal
├── standard signal
└── realtime signal
```

- **standard signal**: Signals are integer-based notifications sent to processes or threads to notify about system events, errors (e.g., segmentation faults), or software interrupts (e.g., SIGTERM to terminate a process).[8][1]
- **realtime signal**: An extension of standard signals, supporting queuing of multiple signals and the ability to send small data payloads with each signal. Used for complex event notification across processes.[6]

***

## synchronization

```text 
synchronization
├── semaphore
│   ├── System V semaphore
│   └── POSIX semaphore
│       ├── named
│       └── unnamed
├── file lock
│   ├── "record" lock (fcntl())
│   └── file lock (flock())
├── mutex (threads)
└── condition variable (threads)
```

### semaphore

- **System V semaphore**: Kernel-managed counters used to synchronize access to shared resources. System V semaphores support operations on multiple counters simultaneously.[1][6]
- **POSIX semaphore**: Standardized version of semaphores, allowing both named (exist beyond process lifetime, accessible system-wide) and unnamed (used within related processes) types for fine-grained resource management.[3][2]
  - **named**: Can be accessed by unrelated processes and persist beyond process termination.
  - **unnamed**: Exist only in memory, used among related processes or threads.[3]

### file lock

- **"record" lock (fcntl())**: Allows locking specific byte ranges ("records") within a file to coordinate access among processes, enabling more complex sharing patterns than whole-file locks.[3]
- **file lock (flock())**: Provides whole-file locking for exclusive (write) or shared (read) access among processes. Easier to use, but less flexible than record locks.[3]

### mutex (threads)

- **mutex**: A mutual exclusion primitive for synchronizing access to shared data among threads within the same process. Mutexes ensure only one thread accesses the critical section at a time, preventing race conditions.[2]

### condition variable (threads)

- **condition variable**: Used in combination with mutexes, condition variables allow threads to wait for specific conditions to occur, commonly used for producer-consumer scenarios and coordinating complex thread interactions.[2]

***

