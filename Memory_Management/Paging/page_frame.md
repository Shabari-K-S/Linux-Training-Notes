# Page Frame

A **page frame** (also called a physical page) is a fixed-size, contiguous block of **physical memory (RAM)** in the computer.

***

### Key Points:

- Physical memory (RAM) is divided into equal-sized blocks called **page frames** (typically 4 KB in size).
- When a program runs, its **virtual memory pages** are mapped by the operating system to these physical page frames.
- The mapping is managed by the **Memory Management Unit (MMU)** using **page tables**.
- The smallest unit of memory allocation and management by the OS is usually one page frame.
- Linux and most modern OSes use this paging mechanism to allow flexible and efficient use of memory.

***

### How it Works:

- Virtual address space of a process is divided into pages.
- Physical memory is divided into page frames of the same size.
- The OS loads virtual pages into free page frames as needed.
- This allows non-contiguous physical memory to be used as if it were contiguous to processes.

***

### Example:

If the page size is 4 KB,  
- Virtual page 0 of a process might map to page frame 125 in RAM.  
- Virtual page 1 might map to page frame 560, and so on.

***

### Why Page Frames?

- Facilitates **virtual memory** by isolating process address spaces.
- Enables **paging**, where only needed pages are loaded into physical memory.
- Helps with efficient use and sharing of physical RAM.

***

### Additional Note:

- The term “page frame number (PFN)” refers to the index number of a page frame in physical memory.
- Managing page frames is crucial for OS memory management including paging and swapping.
