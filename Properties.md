In this page, you will learn about terminal properties and how you can use TDK
to manipulate them.

# Standard Streams

The terminal contains internally has three standard data streams:

- input stream (`stdin`): where programs usually receive data and events from.
- output stream (`stdout`): where programs are meant to output regular tense
                            messages.
- error stream (`stderr`): where programs are meant to output error tense
                           messages. It is also an output stream.

Each of those streams can be redirected/piped to other programs or files by
using a shell scripting language.

You can check the status of these streams by using the following TDK's function:

## `istty` Function

### Declaration

```c
int istty(FILE *fd);
```

### Brief

Checks if a standard stream is connected to a terminal (TTY).

### Parameters

- `fd`: the `FILE*` pointer of the standard stream. It must be: `stdin`,
	`stdout` or `stderr`.

### Return Values

It returns `1` if the stream is a TTY and `0` if it is not.

### Examples

```c
printf(":: Input  : %d.\n", istty(stdin));  /* Checks if stdin is tty. */
printf(":: Output : %d.\n", istty(stdout)); /* Checks if stdout is tty. */
printf(":: Error  : %d.\n", istty(stderr)); /* Checks if stderr is tty. */
```

# Title & Tab Bars

The terminal title or tab bars displays the name of the terminal. You can
manipulate it by using the following TDK's function:

## `setname` Function

### Declaration

```c
void setname(char *name);
```

### Brief

Sets the terminal name show in the title or tab bars.

### Parameters

- `name`: the name to be set.

### Examples

```c
setname("My Application"); /* Sets the terminal name. */
```

# Screen & Cursor

The terminal can be interpreted as a screen composed by a two-dimensional grid
of characters: where columns are laid horizontally, and lines vertically. It
also has a cursor: a position that marks where new text will be written at.

In the terminal grid, columns increase to the right, and lines increase to the
bottom. The top left corner of the screen is the origin position, which TDK
consider as `(column: 0, line: 0)`.

## `DRT` Enum

The available directions for movements in the terminal screen are catalogued
in TDK's `DRT` enum:

```c
enum {
	DRT_U = 'A', /* Up Direction */
	DRT_D,       /* Down Direction */
	DRT_R,       /* Right Direction */
	DRT_L        /* Left Direction */
};
```

Each direction value in this enum contains its respective ANSI value.

You can manipulate the terminal screen and cursor by using the following TDK's
function:

## `getsize` Function

### Declaration

```c
int getsize(int *col, int *ln);
```

### Brief

A function that gets the terminal screen size.

### Parameters

- `col`: the memory address where the total of columns in the terminal screen
         will be stored at. It might be `NULL`.
- `ln`: the memory address where the total of lines in the terminal screen
        will be stored at. It might be `NULL`.

### Return Value

It returns `0` on success and `1` on failure. It may fail if the standard output
and error streams are being redirected.

### Examples

```c
int col = 0, ln = 0;
if (getsize(&col, &ln)) {
	/* Add optional error handling here. */
}
printf(":: Total of columns : %d.\n", col);
printf(":: Total of lines   : %d.\n", ln);
```

## `getcurpos` Function

### Declaration

```c
int getcurpos(int *col, int *ln);
```

### Brief

A function that gets the terminal cursor position.

Its name stands for "get cursor position".

This function will perform a seek through the standard input buffer in order to
find the cursor position answer given by the terminal, leading to emptying it
partial or completely.

### Parameters

- `col`: the memory address where the column of the cursor will be stored at.
         It might be `NULL`.
- `ln`: the memory address where the line of the cursor will be stored at. It
        might be `NULL`.

### Return Value

It returns `0` on success and `1` on failure. It may fail if the standard input
stream or the standard output and error streams are being redirected.

### Examples

```c
int col = 0, ln = 0;
if (getcurpos(&col, &ln)) {
	/* Add optional error handling here. */
}
printf(":: Cursor Column : %d.\n", col);
printf(":: Cursor Line   : %d.\n", ln);
```

## `setcurpos` Function

### Declaration

```c
void setcurpos(int col, int ln);
```

### Brief

Sets the terminal cursor position.

Its name stands for "set cursor position".

### Parameters

- `col`: the column to be set.
- `ln`: the line to be set.

To ensure that the cursor fits within the terminal screen boundaries, values on
overflow will always get rounded.

### Examples

```c
setcurpos(0, 0);  /* Sets the cursor position at (column: 0, line: 0). */
setcurpos(5, 10); /* Sets the cursor position at (column: 5, line: 10). */
```

## `movecur` Function

### Declaration

```c
void movecur(int drt, int stp);
```

### Briefs

Moves the terminal cursor in a direction.

### Parameters

- `drt`: the direction to move it. It must be a value of the `DRT` enum.
- `stp`: the number of steps to move it.

The cursor will always remain within the terminal screen boundaries no matter
what movement it performs.

### Examples

```c
movecur(DRT_U, 2); /* Moves the cursor up 2 lines. */
movecur(DRT_D, 5); /* Moves the cursor down 5 lines. */
movecur(DRT_R, 1); /* Moves the cursor right 1 column. */
movecur(DRT_L, 3); /* Moves the cursor left 3 columns. */
```

## CLN Enum

After some contents have been written to the screen, you might want to clean it.
The TDK's `CLN` (abbreviation for *cleaning*) enum contains all the available
regions of the terminal screen that can be clean:

```c
enum {
	CLN_SCR, /* Targets the whole screen. */
	CLN_LN   /* Targets the cursor line. */
};
```

You can perform a cleaning by using the following TDK's function:

## `clear` Function

### Declaration

```c
void clear(int cln);
```

### Brief

Clears a region of the terminal screen.

### Parameters

- `cln`: the region to be clean. It must be a value of the `CLN` enum.

### Examples

```c
clear(CLN_SCR); /* Clears the whole screen. */
clear(CLN_LN);  /* Clears the cursor line. */
```

# Alt Screen

The alt screen is a secondary terminal screen that can be used in applications.
It allows them to have different screens when running and to restore the
original screen when they exit.

You manipulate the alt screen by using the following TDK's function:

## `setaltscr` Function

### Declaration

```c
void setaltscr(int isenb);
```

### Brief

Sets the terminal alt screen.

### Parameters

- `isenb`: a boolean that indicates if the screen should be enabled, if `true`,
           or disabled, if `false`.

Enabling the alt screen while it is already enabled will reset it.

### Examples

```c
setaltscr(1);              /* Enables the alt screen. */
puts("Here Are Dragons!"); /* Writes a cool message to the screen. */
getchar();                 /* Freezes the user inside of the alt screen until
                              the Enter key is pressed. */
setaltscr(0);              /* Disables the alt screen. */
```

# Sounds

The terminal usually has a sound device it can interact with. You can use the
following TDK's function to manipulate it.

## `beep` Function

### Declaration

```c
void beep(void);
```

### Brief

Makes the terminal emit a beep sound. Sound, volume and output device may be
affected by the terminal and operating system settings as well by the hardware
in use.

### Examples

```c
beep(); /* Emits a beep sound. */
```
