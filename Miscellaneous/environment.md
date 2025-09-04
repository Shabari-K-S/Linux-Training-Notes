# Environment Variables Overview in C

- Environment variables are key-value pairs maintained by the operating system and accessible to processes.
- In C, environment variables can be accessed and manipulated within a process using functions and variables like `environ`, `getenv()`, and `putenv()`.

## Accessing Environment Variables

- The external variable `char **environ` holds the environment for the current process as an array of strings, each in the format `"KEY=VALUE"`.

### Example from first code snippet:
```c
extern char **environ;

int main(int argc, char *argv[])
{
    char **ep;
    for (ep = environ; *ep != NULL; ep++)
        printf("\n (%s)",*ep);
    return 0;
}
```
- This code iterates through all environment variables and prints them one per line.
- Each entry in `environ` is a string representing one environment variable and its value.
- `environ` is globally accessible within the process, not limited to `main()`[user code].

## Using `getenv()` to Retrieve Environment Variable Values

- The function `char *getenv(const char *name)` returns the value of the environment variable `name` or `NULL` if not set.

### Example from second code snippet:
```c
int main () {
   printf("PATH : (%s)\n", getenv("PATH"));
   printf("HOME : (%s)\n", getenv("HOME"));
   return 0;
}
```
- Prints the values of `PATH` and `HOME` environment variables.
- `getenv` is read-only; it does not allow modifying environment variables but only fetching their values.

## Modifying Environment Variables with `putenv()`

- The function `int putenv(char *string)` sets or adds an environment variable.
- The argument must be in the form `"KEY=VALUE"`. Note the string is directly added to the environment, so care must be taken with memory management.

### Example from third combined code snippet:
```c
putenv("PARAM1=1024");
printf("PARAM1 :(%s)\n", getenv("PARAM1"));
```
- Adds a new environment variable `PARAM1` with value `1024`.
- The variable is accessible using `getenv()` anywhere in the process after setting it.

## Environment Variable Scope in the Process

- Environment variables set or modified via `putenv()` or inherited from the parent process are available **everywhere** in the process, not just in `main()`.
- Demonstrated by calling a function `call_func1()` that accesses `PARAM1`:
```c
void call_func1(void){
    printf("inside function call_func1: PARAM1 :(%s)\n", getenv("PARAM1"));
}
```
- This prints the value of `PARAM1` set earlier, showing environment persistence across functions.

## Summary of Key Points

| Concept                      | Description                                           |
|------------------------------|-------------------------------------------------------|
| `environ`                    | External variable holding all environment strings     |
| `getenv("VAR")`              | Get value of environment variable `"VAR"`             |
| `putenv("VAR=value")`        | Set or add environment variable                        |
| Environment visibility       | Variables are accessible throughout the whole process |
| Environment strings format   | `"KEY=VALUE"`                                          |

## Additional Notes

- Environment changes via `putenv()` affect the current process and its children but **not** the parent process or unrelated processes.
- Modifying `environ` or using `putenv()` should be done cautiously as improper usage can lead to undefined behavior.
- Standard practice is to use `setenv()` and `unsetenv()` where available for safer environment handling, but `putenv()` is widely supported.

