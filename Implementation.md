This page contains the documentation reserved for the library implementation.
It will only be required for those who want to work with its code base.

## Macros

### `IN_PROC_ATTR` Macro

#### Declaration

```c
#ifdef _WIN32
#define IN_PROC_ATTR (ENABLE_LINE_INPUT | ENABLE_ECHO_INPUT)
#else
#define IN_PROC_ATTR (ICANON | ECHO)
#endif
```

#### Brief

A collection of the attributes related to input processing. They are adapted
for Windows and UNIX and are used to enable and disable the terminal raw mode.

They can be set by using TDK's `set_attr` function.

## Functions

### `calc_dgts` Function

#### Declaration

```c
static int calc_dgts(int n);
```

#### Brief

Calculates the number of digits of a positive number. Useful to calculate sizes
for dynamic memory allocation.

Its name stands for "calculate digits".

#### Parameters

- `n`: the number to be checked.

#### Return Values

It returns the number of digits of the number.

#### Examples

```c
calc_dgts(100);
calc_dgts(10);
```

### `set_attr` Function

#### Declaration

```c
static int set_attr(FILE *fd, int attr, int is_enb);
```

#### Brief

Sets one or multiple attributes of a standard stream.

Its name stands for "set attribute".

#### Parameters

- `fd`: the file descriptor of the stream. It must be `stdin`, `stdout` or
  `stderr`.
- `attr`: one or multiple attributes concatenated using the bitwise OR (`|`)
  operator to be set. They are specific to each operating system.
- `is_enb`: a boolean that indicates if the attributes should be enabled, if
  `true`, or disabled, if `false`.

On Windows, the attributes will be set into the console stream mode. On UNIX,
the attributes will be set into the `c_lflag` property of the stream.

#### Return Values

It returns `0` if the attributes were set successfully, and `1` if not.

It may fail if the stream is being redirected or the set of attributes are
invalid.

#### Examples

```c
#ifdef _WIN32
/* Enable the processing of ANSI escape sequence on Windows. */
!set_attr(stdout, ENABLE_VIRTUAL_TERMINAL_PROCESSING, 1) ||
!set_attr(stderr, ENABLE_VIRTUAL_TERMINAL_PROCESSING, 1);

/* Disables input processing attributes on Windows, putting the terminal into
   raw mode. */
set_attr(stdin, ENABLE_LINE_INPUT | ENABLE_ECHO_INPUT, 0);
#endif
```

### `write_ansi` Function

#### Declaration

```c
static void write_ansi(const char *msg);
```

#### Brief

Writes a message to the standard output or error streams if they are TTY. The
processing of ANSI escape sequences will be enabled.

#### Parameters

- `msg`: the message to be written.

#### Examples

```c
write_ansi("\7");	      /* Emits the beep sound. */
write_ansi("\33[2J\33[1;1H"); /* Clears the terminal screen. */
```

### `write_ansif` Function

#### Declaration

```c
static void write_ansif(int len, const char *fmt, ...);
```

#### Brief

Allocates, format and writes a message to the standard output or error streams
if they are TTY. The processing of ANSI escape sequences will be enabled.

Its name stands for "write ANSI formatted".

#### Parameters

- `len`: the size to be allocated.
- `fmt`: the format to be used. It is the same used in `printf` function family.
- `...`: the arguments to be used in the format.

#### Examples

```c
/* Sets the terminal head. */
char head[] = "My Application";
write_ansif(strlen(head) + 6, "\33]0;%s\7", head);
```
