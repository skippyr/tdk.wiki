## Standard Streams

The terminal contains three data streams:

- input stream (`stdin`): where programs usually receive data and events from.
- output stream (`stdout`): where programs are meant to output regular tense
  messages.
- error stream (`stderr`): where programs are meant to output error tense
  messages.

Each of those streams can be redirected/piped to other programs or files by
using a shell scripting language. You can check the status of a stream by using
TDK's `is_tty` function.

## Title And Tab Bars

The terminal, in GUI environments, usually has a title or tab bar where its
name is displayed. You can set its name by using TDK's `set_head` function.

## Screen And Cursor

The terminal can be interpreted as a screen composed by a two-dimensional grid
of characters: where columns are laid horizontally, and lines vertically. It
also has a cursor: a position that marks where new text will be written at.

In the terminal grid, columns increase to the right, and lines increase to the
bottom. The top left corner of the screen is the origin position, which TDK
consider as `(column = 0, line = 0)`.

After some contents have been written to the screen, you might want to clean it.
The TDK's `CLN` enum contains all the available regions of the terminal screen
that can be clean.

You can manipulate the screen by using TDK's functions: `get_size` and `clear`.

You can manipulate the cursor by using TDK's functions: `get_cur_pos` and
`set_cur_pos`.

## Alt Screen

The alt screen is a secondary terminal screen that can be used in applications.
It allows them to have different screens when running and to restore the
original screen when they exit.

You manipulate the alt screen by using the TDK's `set_alt_scr` function.

## Sounds

The terminal usually has a sound device it can interact with. You can manipulate
it by using TDK's `beep` function.

## Enums

### `CLN` Enum

#### Declaration

```c
enum CLN
{
	CLN_SCR, /* Targets the whole screen. */
	CLN_LN   /* Targets the cursor line. */
};
```

#### Brief

A collection of the available regions of the terminal screen that can be clean.
A region can be clean by using TDK's `clear` function.

Its name stands for "cleaning".

## Functions

### `get_cur_pos` Function

#### Declaration

```c
int get_cur_pos(int *col, int *ln);
```

#### Brief

Gets the terminal cursor position.

Its name stands for "get cursor position".

#### Parameters

- `col`: the memory address where the column of the cursor will be stored at.
  If not desired, it may be set to `NULL`.
- `ln`: the memory address where the line of the cursor will be stored at.
  If not desired, it may be set to `NULL`.

#### Return Values

It returns `0` if the cursor position was got successfully, and `1` if not.
Values will only be set on success.

It may fail if the standard input and standard output and error streams are
being redirected.

#### Side Effects

- As it reads the terminal answer given in the standard input, it may lead to
  emptying its buffer partial or completelly.
- After reading the terminal anwer, the terminal will always have its raw mode
  disabled.

#### Examples

```c
int col = 0, int ln = 0;
if (get_cur_pos(&col, &ln)) {
	/* Add optional error handling here. */
}
printf(":: Cursor Column : %d.\n", col);
printf(":: Cursor Line   : %d.\n", ln);
```

### `get_size` Function

#### Declaration

```c
int get_size(int *col, int *ln);
```

#### Brief

Gets the terminal screen size.

#### Parameters

- `col`: the memory address where the number of columns in the screen will be
  stored at. If not desired, it may be set to `NULL`.
- `ln`: the memory address where the number of lines in the screen will be
  stored at. If not desired, it may be set to `NULL`.

#### Return Values

It returns `0` if the screen size was got successfully, and `1` if not. Values
will only be set on success.

It may fail if the standard output and error streams are being redirected.

#### Examples

```c
int col = 0, int ln = 0;
if (get_size(&col, &ln)) {
	/* Add optional error handling here. */
}
printf(":: Total Of Columns : %d.\n", col);
printf(":: Total Of Lines   : %d.\n", ln);
```

### `is_tty` Function

#### Declaration

```c
int is_tty(FILE *fd);
```

#### Brief

Checks if a standard stream is connected to a terminal screen (TTY).

#### Parameters

- `fd`: the file descriptor of the stream. It must be `stdin`, `stdout` or
  `stderr`.

#### Return Values

It returns `1` if the stream is a TTY, and `0` if not.

#### Examples

```c
if (!is_tty(stdin) || !is_tty(stdout) && !is_tty(stderr)) {
	/* Add optional error handling here. */
}
printf(":: Input  : %d.\n", is_tty(stdin));  /* Checks if stdin is TTY. */
printf(":: Output : %d.\n", is_tty(stdout)); /* Checks if stdout is TTY. */
printf(":: Error  : %d.\n", is_tty(stderr)); /* Checks if stderr is TTY. */
```

### `beep` Function

#### Declaration

```c
void beep(void);
```

#### Brief

Makes the terminal emit a beep sound. Sound, volume and output device may be
affected by the terminal and operating system settings as well by the hardware
in use.

#### Examples

```c
beep(); /* Emits a beep sound. */
```

### `clear` Function

#### Declaration

```c
void clear(int cln);
```

#### Brief

Clears a region of the terminal screen.

#### Parameters

- `cln`: the region to clear. It must be a value of TDK's `CLN` enum.

#### Examples

```c
clear(CLN_SCR);	/* Clears the whole screen. */
clear(CLN_LN);	/* Clears the cursor line. */
```

### `set_alt_scr` Function

#### Declaration

```c
void set_alt_scr(int is_alt);
```

#### Brief

Sets the terminal alt screen.

Its name stands for "set alt screen".

#### Parameters

- `is_alt`: a boolean that indicates if the screen should be enabled, if `true`,
   or disabled, if `false`.

Enabling the alt screen while it is already enabled will reset it.

#### Examples

```c
set_alt_scr(1);		   /* Enables the alt screen. */
puts("Here Are Dragons!"); /* Writes a cool message to the screen. */
getchar();		   /* Freezes the user inside of the alt screen until
			      the Enter key is pressed. */
set_alt_scr(0);		   /* Disables the alt screen. */
```

### `set_cur_pos` Function

#### Declaration

```c
void set_cur_pos(int col, int ln);
```

#### Brief

Sets the terminal cursor position.

Its name stands for "set cursor position".

#### Parameters

- `col`: the column to be set.
- `ln`: the line to be set.

The terminal will always round values on overflow to fit within its screen
boundaries.

#### Examples

```c
set_cur_pos(0, 0); /* Sets cursor position at (column = 0, line = 0). */
set_cur_pos(5, 1); /* Sets cursor position at (column = 5, line = 1). */
```

### `set_head` Function

#### Declaration

```c
void set_head(const char *head);
```

#### Brief

Sets the name show in GUI environment title/tab bars.

#### Parameters

- `head`: the name to be set.

#### Examples

```c
set_head("My Application");
```
