# Symbolic and Hard Links: link(), symlink(), and readlink()

***

### Overview of Links in Filesystems

- In Unix-like filesystems, **links** allow multiple filenames (directory entries) to reference the same file content.
- There are two main types of links:
  - **Hard links**: Additional directory entries pointing directly to the same inode (file data).
  - **Symbolic links (symlinks)**: Special files that act as pointers referencing the pathname of another file or directory.
- Links enable flexible filesystem navigation, backups, sharing files without duplication, and more.

***

### link(): Hard Link Creation

- **Purpose:** Create a new hard link to an existing file.
- **Prototype:**  
  ```c
  int link(const char *oldpath, const char *newpath);
  ```
- **Parameters:**
  - `oldpath`: Path to an existing file.
  - `newpath`: New directory entry (hard link) pointing to the same inode.
- **Behavior:**
  - Creates a new directory entry pointing to the same inode as `oldpath`.
  - Both names refer indistinguishably to the same file content.
  - Increments the file's link count.
- **Restrictions:**
  - Cannot create hard links to directories (prohibited to avoid filesystem cycles).
  - Must be on the same filesystem.
- **Use case:** Multiple hard references to one file, e.g., backup tools avoid duplicating data.
- **Return:**
  - 0 on success, -1 on failure.

***

### symlink(): Symbolic Link Creation

- **Purpose:** Create a symbolic (soft) link pointing to a pathname.
- **Prototype:**  
  ```c
  int symlink(const char *target, const char *linkpath);
  ```
- **Parameters:**
  - `target`: The pathname that the symlink will point to (can be relative or absolute).
  - `linkpath`: Pathname of the new symbolic link.
- **Behavior:**
  - Creates a special file of type symbolic link containing the string `target`.
  - The symlink is resolved by filesystem path traversal.
  - Symlinks can cross filesystem boundaries.
  - Can point to nonexistent targets (dangling symlinks).
- **Use case:** Flexible redirection, shortcuts, links spanning filesystems.
- **Return:**
  - 0 on success, -1 on failure.

***

### readlink(): Read Symbolic Link Content

- **Purpose:** Read the target pathname of a symbolic link.
- **Prototype:**  
  ```c
  ssize_t readlink(const char *pathname, char *buf, size_t bufsiz);
  ```
- **Parameters:**  
  - `pathname`: Path to the symbolic link file.
  - `buf`: Buffer to store the link target path.
  - `bufsiz`: Size of the buffer `buf`.
- **Behavior:**
  - Copies the contents of the symlink (the string it points to) into `buf`.
  - Does not append a null terminator; caller must handle this.
- **Return:**
  - Number of bytes placed in `buf` on success.
  - -1 on failure.
- **Use case:** Resolve or manipulate the target of symlinks without recursion.

***

### Filesystem Navigation and Link Concepts

| Feature         | Hard Link                              | Symbolic Link                        |
|-----------------|--------------------------------------|------------------------------------|
| Points to       | Same inode (file content directly)   | Pathname string                    |
| Can cross filesystems | No                               | Yes                                |
| Can link to directories | No                             | Yes                                |
| Can point to non-existent files | No                       | Yes (dangling symlinks)             |
| Link count affects file deletion | Yes                         | No (unlinking symlink removes only symlink) |
| Resolving links by kernel | Directly accesses inode             | Kernel follows pathname in symlink |
| Typical use     | Backup, file sharing, multi-reference | Shortcuts, flexible redirection     |

***

### Example Usage

```c
#include <unistd.h>
#include <stdio.h>
#include <stdlib.h>

int main() {
    // Create a hard link
    if (link("original.txt", "hardlink.txt") == -1) {
        perror("link");
    }

    // Create a symbolic link
    if (symlink("original.txt", "symlink.txt") == -1) {
        perror("symlink");
    }

    // Read the symbolic link's content
    char buf[1024];
    ssize_t len = readlink("symlink.txt", buf, sizeof(buf) - 1);
    if (len == -1) {
        perror("readlink");
    } else {
        buf[len] = '\0'; // Null terminate
        printf("symlink.txt points to: %s\n", buf);
    }

    return 0;
}
```

***

### Summary

| Syscall  | Description                         | Key Notes                              |
|----------|-------------------------------------|--------------------------------------|
| `link()` | Hard link creation                  | Same inode, no dirs, same filesystem |
| `symlink()` | Symbolic link creation            | Pathname stored, can cross filesystems, dirs allowed, dangling OK |
| `readlink()` | Read contents of symbolic link   | Returns target path string (not null-terminated) |

***

This comprehensive explanation covers how `link()`, `symlink()`, and `readlink()` handle hard and symbolic links, their system-level semantics, usage restrictions, and how they facilitate filesystem navigation.
