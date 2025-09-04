# Buddy Allocation System for Managing Free Memory Blocks: In-Depth Documentation

***

### Theory

- The **Buddy Allocation System** is a memory management algorithm used by the Linux kernel to manage free physical memory efficiently.
- It organizes free memory into blocks whose sizes are **powers of two** (e.g., 1, 2, 4, 8 pages).
- When a memory allocation request is made, the system tries to find a block of the smallest possible size (order) that fits the request.
- If only larger blocks are available, the block is **split recursively** into halves ("buddies") until the desired size is reached.
- When blocks are freed, the allocator attempts to **coalesce (merge) buddies** back into larger blocks to reduce fragmentation.
- The approach balances fast allocation/deallocation with minimal external fragmentation.

***

### How Buddy Allocator Works

- Memory is divided into **orders**; order $$ k $$ corresponds to block size $$ 2^k \times \text{PAGE\_SIZE} $$.
- The allocator maintains an array (free_area) of free lists, each list containing blocks of a given order.
- Allocation:
  - Search free list at requested order.
  - If not found, look for higher order and split blocks down.
- Deallocation:
  - Buddy blocks are merged back if free.
  - Enables efficient reuse of large blocks.
- The buddy of a block can be found using a bitwise XOR operation on its address.

***

### Strengths and Limitations

| Strengths                             | Limitations                          |
|-------------------------------------|------------------------------------|
| Fast allocation and deallocation    | Internal fragmentation (block sizes are powers of two) |
| Easy splitting and merging buddies  | Minimum allocation unit is page-sized |
| Reduces external fragmentation      | Not well-suited for small object allocation |
| Simple data structures and algorithms | Coalescing overhead, complexity with many small allocations |

***

### Conceptual Example

Imagine a memory of 1024 KB initially all free.

- Request 100 KB: allocate a 128 KB block (next power of two).
- Request 20 KB: allocate a 32 KB block.
- When blocks are freed, the allocator merges adjacent free blocks back into larger buddies.

***

### Code Concept (Simplified)

```c
#define MAX_ORDER 11  // max block size = 2^(MAX_ORDER - 1) pages

struct free_area_t {
    struct list_head free_list; // list of free blocks
    unsigned long nr_free;      // number of free blocks
};

struct free_area_t free_area[MAX_ORDER];

// XOR buddy address calculation
static unsigned long buddy_of(unsigned long addr, int order) {
    return addr ^ (1 << (order + PAGE_SHIFT));
}

// Allocate block at order
void *buddy_alloc(int order) {
    if (!free_area[order].nr_free) {
        // Try higher order, split and add buddies
    }
    // Remove block from free_list and mark allocated
    // Return block address
}

// Free block and try to merge buddies
void buddy_free(void *block, int order) {
    unsigned long addr = (unsigned long)block;
    while (order < MAX_ORDER - 1) {
        unsigned long buddy_addr = buddy_of(addr, order);
        if (buddy is free) {
            // remove buddy from free list
            addr = min(addr, buddy_addr);
            order++;
        } else {
            break;
        }
    }
    // Add coalesced block to free list at order
}
```

***

### Kernel Usage

- The Linux kernel uses a **buddy allocator per memory zone** (ZONE_DMA, ZONE_NORMAL, etc.).
- The buddy system allocates **contiguous physical pages**, critical for DMA and hardware.
- Higher-level allocators (`kmalloc()`, slab caches) request pages from the buddy allocator.
- This layered approach helps the kernel efficiently handle allocations from tiny kernel objects to large buffers.

***

### Example Usage in Kernel Code

```c
unsigned long alloc_pages_example(void) {
    // GFP_KERNEL can sleep; blocks until memory available
    struct page *page = alloc_pages(GFP_KERNEL, order);
    if (!page) {
        printk(KERN_ERR "Page allocation failed\n");
        return 0;
    }
    return page_to_phys(page);
}

void free_pages_example(struct page *page, unsigned int order) {
    __free_pages(page, order);
}
```

***

### Dos and Don’ts

| Dos                                               | Don’ts                                            |
|--------------------------------------------------|--------------------------------------------------|
| Use buddy allocator for large contiguous page requests | Don’t use buddy allocator for small, frequent allocations|
| Combine with slab allocator for finer granularity | Don’t expect perfect fragmentation avoidance |
| Consider ordering carefully for efficient splitting | Avoid repeated splitting and merging if possible |
| Use correct allocation flags depending on context | Don’t use blocking allocations in atomic context |
| Monitor zone fragmentation and tune system when necessary | Don’t ignore memory pressure warnings            |

***

### Summary

The **buddy allocation system** is a fundamental Linux kernel memory allocator for managing free contiguous physical pages efficiently, leveraging a binary buddy approach to balance quick splits/coalesces with fragmentation control. It underpins higher-level kernel allocators and is crucial for kernel stability and performance.

***

This in-depth documentation provides a solid understanding of one of Linux kernel's core memory management subsystems.

If desired, detailed internal data structures or tracing allocation examples can be supplied.Filename: **buddy_allocation_system.md**

***

# Buddy Allocation System for Managing Free Memory Blocks: In-Depth Documentation

***

### Theory

- The **Buddy Allocation System** is a binary tree based memory management algorithm used by the Linux kernel to efficiently allocate and free physical memory.
- It organizes free memory into blocks sized as powers of two: $$2^k \times \text{PAGE\_SIZE}$$.
- On allocating memory:
  - The smallest block fitting the request is found.
  - Larger blocks are split recursively into pairs ("buddies") until the needed size is reached.
- On freeing memory:
  - The system attempts to merge ("coalesce") the freed block with its buddy to form a larger block, reducing fragmentation.
- Buddy system allows for quick allocation and deallocation while controlling external fragmentation.

***

### How Buddy Allocator Works

- The allocator maintains an array `free_area[MAX_ORDER]` of free lists, each corresponding to a block size/order.
- A block’s buddy’s address is found by flipping a bit in the block’s address.
- Allocation searches the free list of the requested order, or higher orders if needed, splitting as necessary.
- Deallocation attempts to merge with buddies, recursively.

***

### Advantages and Disadvantages

| Advantages                          | Disadvantages                   |
|-----------------------------------|--------------------------------|
| Fast allocation and deallocation  | Internal fragmentation (due to power-of-two sizing) |
| Easy to implement and maintain    | Minimum allocation unit is one page |
| Supports contiguous physical memory | Not efficient for small, frequent allocations |
| Reduces external fragmentation    | Partial wasting within blocks   |

***

### Conceptual Code Snippet

```c
#define MAX_ORDER 11  // max block size = 2^(MAX_ORDER-1) pages

// Calculate buddy address using XOR
unsigned long buddy_of(unsigned long addr, int order) {
    return addr ^ (1 << (order + PAGE_SHIFT));
}

// Allocation pseudocode
void *buddy_alloc(int order) {
    if (free_area[order].list is empty) {
        block = buddy_alloc(order + 1);
        if (block) {
            split block into 2 buddies;
            add one buddy to free_area[order];
            return other buddy;
        }
        return NULL;
    }
    else {
        remove block from free_area[order];
        return block;
    }
}

// Free pseudocode
void buddy_free(void *block, int order) {
    addr = block address;
    while (order < MAX_ORDER-1) {
        buddy_addr = buddy_of(addr, order);
        if (buddy at buddy_addr is free) {
            remove buddy from free_area[order];
            addr = min(addr, buddy_addr);
            order++;
        } else {
            break;
        }
    }
    add block to free_area[order];
}
```

***

### Kernel API Examples

```c
// Allocate contiguous pages of order n (2^n pages)
struct page *page = alloc_pages(GFP_KERNEL, order);
if (!page) {
    printk(KERN_ERR "alloc_pages failed\n");
}

// Free pages
__free_pages(page, order);
```

***

### Dos and Don’ts

| Dos                                      | Don’ts                                   |
|------------------------------------------|-----------------------------------------|
| Use buddy for large contiguous page allocations | Don’t use for tiny, frequent allocations (use slab allocator instead) |
| Understand and tune allocation flags appropriately | Don’t allocate blocking memory in atomic contexts |
| Monitor fragmentation using kernel tools | Don’t ignore memory pressure or fragmentation symptoms |
| Pair with slab allocator for efficient small object management | Don’t implement redundant allocators on top without reason |

***

### Summary

The buddy allocation system efficiently manages free physical memory blocks in powers of two, using splitting and merging to reduce fragmentation and optimize allocation speed. It is fundamental in Linux kernel memory management, balancing simplicity with efficiency.

