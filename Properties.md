## Standard Streams

The terminal contains three data streams:

- input stream (`stdin`): where programs usually receive data and events from.
- output stream (`stdout`): where programs are meant to output regular tense
  messages.
- error stream (`stderr`): where programs are meant to output error tense
  messages.

Each of those streams can be redirected/piped to other programs or files by
using a shell scripting language. You can check the status of a stream by using
TDK's `tdk_isTTY` function.

## Title And Tab Bars

The terminal, in GUI environments, usually has a title or tab bar where its
name is displayed. You can set its name by using TDK's `tdk_setTitle` function.

## Screen And Cursor

The terminal can be interpreted as a screen composed by a two-dimensional grid
of characters: where columns are laid horizontally, and lines vertically. It
also has a cursor: a position that marks where new text will be written at.

In the terminal grid, columns increase to the right, and lines increase to the
bottom. The top left corner of the screen is the origin position, which TDK
consider as `(column = 0, line = 0)`.

After some contents have been written to the screen, you might want to clean it.
The TDK's `tdk_CleaningRegion` enum contains all the available regions of the
terminal screen that can be clean.

You can manipulate the screen by using TDK's functions: `tdk_getSize` and
`clear`.

You can manipulate the cursor by using TDK's functions: `tdk_getCursorPosition`
and `tdk_setCursorPosition`.

## Alternate Screen

The alternate screen is a secondary terminal screen that can be used in
applications. It allows them to have different screens when running and to
restore the original screen when they exit.

You manipulate the alt screen by using the TDK's `tdk_setAlternateScreen`
function.

## Sounds

The terminal usually has a sound device it can interact with. You can manipulate
it by using TDK's `tdk_beep` function.

## Enums

### `tdk_CleaningRegion` Enum

#### Declaration

```c
enum tdk_CleaningRegion {
  tdk_CleaningRegion_Screen,
  tdk_CleaningRegion_CursorLine
};
```

#### Brief

A collection of the available regions for a cleaning.

- `tdk_CleaningRegion_Screen`: the whole screen region.
- `tdk_CleaningRegion_CursorLine`: the cursor line region.

## Functions

### `tdk_getCursorPosition` Function

#### Declaration

```c
int tdk_getCursorPosition(int *column, int *line);
```

#### Brief

Gets the cursor position.

#### Parameters

- `column`: The memory address where the cursor column position will be stored
  at. If not desired, it may be set to `NULL`.
- `lines`: The memory address where the cursor line position will be stored at.
  If not desired, it may be set to `NULL`.

#### Return Values

A boolean that indicates if the position was got successfully and the values
were set. It may fail if: (1) both memory addresses are `NULL`; or (2) the
standard input stream or standard output and error streams are being redirected.

#### Side Effects

- As it reads the terminal answer given through the standard input, it may lead
  to empty its buffer partial or completelly.

#### Examples

```c
int column = 0, line = 0;
if (!tdk_getCursorPosition(&column, &line)) {
  /* Add optional error handling here. */
}
printf(":: Cursor Column : %d.\n", column);
printf(":: Cursor Line   : %d.\n", line);
```

### `tdk_getSize` Function

#### Declaration

```c
int tdk_getSize(int *columns, int *lines);
```

#### Brief

Gets the screen size.

#### Parameters

- `columns`: the memory address where the total of columns in the screen will be
  stored at. If not desired, it may be set to `NULL`.
- `lines`: the memory address where the total of lines in the screen will be
  stored at. If not desired, it may be set to `NULL`.

#### Return Values

A boolean that indicates if the size was got successfully and the values were
set. It may fail if: (1) both memory addresses are `NULL`; or (2) the standard
output and error streams are being redirected.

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
