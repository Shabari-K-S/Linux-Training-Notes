# Slab Allocator and Slab Caches: Efficient Object Caching in Linux Kernel

***

### Theory

- The **Slab Allocator** is a memory management mechanism used in the Linux kernel to efficiently allocate and reuse memory for frequently used kernel objects.
- It sits **on top of the buddy allocator**, which manages free pages of memory.
- The slab allocator works by maintaining **caches** of pre-initialized objects of a fixed size, called **slabs**, improving allocation speed and reducing fragmentation.
- Common kernel structures like processes (`task_struct`), file descriptors, and inodes are allocated via slabs.
- The **main goals** are:
  - Reduce allocation and deallocation overhead.
  - Reuse memory blocks to avoid frequent initialization.
  - Enhance cache locality for better CPU performance.
- Linux has three slab allocator implementations:
  - **SLOB:** Simple allocator, for small systems (low memory footprint).
  - **SLAB:** Original slab allocator, cache-friendly.
  - **SLUB:** Simplified SLAB, default in modern Linux kernels, optimized for concurrency and performance.

***

### Slab Cache Organization

- **Caches:** Maintain slabs for a specific object type or size.
- **Slabs:** Contain multiple objects.
- **Objects:** Kernel data structures allocated to callers.

***

### How Slab Allocator Works Internally

- When an object is freed, its memory remains initialized for reuse.
- Allocation attempts to reuse objects from partially used slabs before requesting new pages from the buddy allocator.
- Slabs track usage with freelists internally.
- Efficient CPU cache utilization is achieved with **cache coloring**, which avoids cache line conflicts.

***

### Example Usage: Creating and Using a Slab Cache

```c
#include <linux/slab.h>
#include <linux/module.h>

struct kmem_cache *my_cache;

struct my_object {
    int data;
    char name[32];
};

static int __init slab_init(void) {
    my_cache = kmem_cache_create("my_cache", sizeof(struct my_object), 0, SLAB_PANIC, NULL);
    if (!my_cache) {
        printk(KERN_ERR "Failed to create slab cache\n");
        return -ENOMEM;
    }

    struct my_object *obj = kmem_cache_alloc(my_cache, GFP_KERNEL);
    if (obj) {
        obj->data = 100;
        strcpy(obj->name, "example");
        printk(KERN_INFO "Object allocated: %s, %d\n", obj->name, obj->data);

        kmem_cache_free(my_cache, obj);
    }
    return 0;
}

static void __exit slab_exit(void) {
    if (my_cache)
        kmem_cache_destroy(my_cache);
}

module_init(slab_init);
module_exit(slab_exit);
MODULE_LICENSE("GPL");
```

***

### Dos and Don’ts

| Dos                                                  | Don’ts                                            |
|------------------------------------------------------|--------------------------------------------------|
| Use slab caches for frequently allocated kernel objects | Don’t use kmalloc for very small or variable-sized objects |
| Use kmem_cache_create() and kmem_cache_alloc() for efficient allocation | Don’t allocate and initialize every object from scratch  |
| Free objects back to the slab cache with kmem_cache_free() | Don’t forget to destroy unused slab caches       |
| Take advantage of SLUB allocator defaults for concurrency | Don’t mix slab allocators without understanding their differences |
| Monitor slab usage with `/proc/slabinfo`              | Don’t ignore slab fragmentation or memory leaks  |

***

### Summary Table

| Concept               | Description                                  | Usage                           |
|-----------------------|----------------------------------------------|--------------------------------|
| Slab Cache            | Collection of slabs for a specific object type | Efficient allocator for kernel objects |
| Slab                  | Block containing multiple allocated objects  | Manages free/used objects       |
| Object                | Individual memory chunk for the kernel structure | Allocated/freed as needed       |
| SLUB Allocator        | Simplified, performant slab allocator         | Default Linux kernel allocator  |

