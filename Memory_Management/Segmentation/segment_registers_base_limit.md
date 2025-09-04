# Segment Registers, Base and Limit Registers: Complete Documentation

***

### Theory

- **Segment Registers** are special CPU registers used in some architectures (notably x86) to hold the selectors that index segment descriptors in the **segment descriptor tables** (GDT, LDT).
- Each segment descriptor contains **base address** (starting point in memory), **segment limit** (size), and access rights.
- The CPU uses **base and limit registers** indirectly through segment registers to translate logical addresses (segment:offset) into linear or physical addresses.
- **Base Register:** Specifies the starting physical or linear address of the segment.
- **Limit Register:** Specifies the size (length) of the segment, limiting access beyond this boundary.
- Segment registers and corresponding base/limit values enable **memory protection** and **address translation**.

***

### Typical Segment Registers (x86 Example)

| Register | Purpose                |
|----------|------------------------|
| CS       | Code Segment           |
| DS       | Data Segment           |
| SS       | Stack Segment          |
| ES, FS, GS| Extra segments (general purpose) |

***

### Address Calculation

Logical address format:  
$$ \text{segment} : \text{offset} $$

To get a linear address:  
$$
\text{linear address} = \text{base} + \text{offset}
$$

- The CPU checks if `offset <= limit` to ensure access is within segment.
- If offset exceeds limit, a **segmentation fault** or **general protection fault** occurs.

***

### Base and Limit Registers

- **Base register:** Holds segment base address.
- **Limit register:** Holds segment size, traditionally 20 bits (1 MiB), extended via granularity flags.
- Used internally by CPU and not generally accessible directly by normal programs.
- Base and limit values are part of **segment descriptors** in GDT/LDT.

***

### Example (Conceptual, Not Real Code)

```c
struct SegmentDescriptor {
    unsigned int base;   // Base address of segment
    unsigned int limit;  // Limit (size) of segment
    unsigned short flags; // Access rights and flags
};

// Logical to linear address translation
unsigned int logical_to_linear(SegmentDescriptor sd, unsigned int offset) {
    if (offset > sd.limit) {
        // Segmentation fault or general protection fault
        throw SegmentationFault();
    }
    return sd.base + offset;
}
```

***

### Dos and Don’ts

| Dos                                                | Don’ts                                         |
|----------------------------------------------------|------------------------------------------------|
| Understand that segment registers provide memory protection | Don’t assume flat addressing without segmentation in all architectures |
| Use base and limit values for address validation and protection | Don’t ignore segment violations; they cause faults |
| Configure segment descriptors carefully in protected mode | Don’t modify segment registers arbitrarily without context |
| Leverage segmentation features if supported (e.g., in embedded or legacy systems) | Don’t write code that mixes segmentation and paging without care |
| Remember modern 64-bit x86_64 uses largely flat segmentation | Don’t assume segment registers control memory layout in 64-bit mode |

***

### Summary

- Segment registers store selectors indexing segment descriptors.
- Segment descriptors contain base (start address) and limit (size).
- Logical addresses use segment:offset model translated via base + offset.
- Segments enforce memory bounds and provide protection.
- Modern OSes often use paging and flat segments; segmentation remains crucial for legacy and some special modes.

***

This documentation provides a strong foundation on segment registers and base/limit registers essential for understanding low-level memory management on segmented architectures.

