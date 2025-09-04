# Dynamic Linking and Static Linking

## Static Linking

- **Definition:** Static linking is the process of copying all necessary library code directly into the program's executable at compile-time.
- **Resulting Executable:** Contains all the code (including routines from libraries) needed to run the program. It is fully self-contained and does not require external libraries at runtime.
- **Advantages:**
  - The executable can run on any compatible system without needing external library files.
  - No risk of "library version mismatches" at runtime.
- **Disadvantages:**
  - The executable is usually larger in size because it contains all linked code.
  - If a library is updated (e.g., a bug fix), the program must be recompiled and relinked to apply the update.
- **Common File Types:** `.exe`, `.a`, `.lib`  
- **When Linking Happens?** At **compile time** or **link time** before execution.

***

## Dynamic Linking

- **Definition:** Dynamic linking means that references to libraries are not made until the program is loaded or executed; the required code is linked only when needed at runtime.
- **Resulting Executable:** Smaller, as it does not contain the actual library code; it just contains references to shared libraries (DLLs or shared objects).
- **Advantages:**
  - Reduces executable size and saves memory if multiple programs use the same library, as only one copy is loaded.
  - Libraries can be updated without recompiling the program; the next run uses the latest version.
- **Disadvantages:**
  - The program depends on the presence and compatibility of external libraries at runtime (“DLL hell”).
  - Startup can be slightly slower due to loading and linking libraries at program start.
- **Common File Types:** `.dll`, `.so`, `.dylib`
- **When Linking Happens?** At **runtime** or **load time**.

***

## Summary Table

| Aspect            | Static Linking                              | Dynamic Linking                          |
|-------------------|---------------------------------------------|------------------------------------------|
| Linking time      | Compile/Link time                           | Runtime/Load time                        |
| Executable size   | Larger (includes all code)                  | Smaller (uses shared libraries)          |
| Library updates   | Requires recompilation                      | Updates applied without recompilation    |
| Dependency        | Self-contained                              | Needs external libraries at runtime      |
| Memory usage      | More if many programs use same library      | Less; libraries shared in memory         |

***

**In short:**  
- **Static linking:** All library code included in your program at build time—large, portable, less flexible.  
- **Dynamic linking:** Program uses shared libraries loaded at runtime—smaller, more flexible, needs libraries present at execution.

