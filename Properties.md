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
/* Allocates memory to host values. */
int column = 0, line = 0;
/* Gets the cursor position. */
if (!tdk_getCursorPosition(&column, &line)) {
  /* Add optional error handling here. */
}
/* Outputs the cursor position. */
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
/* Allocates memory to host values. */
int columns = 0, lines = 0;
/* Gets the screen size. */
if (!tdk_getSize(&columns, &lines)) {
  /* Add optional error handling here. */
}
/* Outputs the size. */
printf(":: Total of columns: %d.\n", columns);
printf(":: Total of lines  : %d.\n", lines);
```

### `tdk_isTTY` Function

#### Declaration

```c
int tdk_isTTY(enum tdk_Stream stream);
```

#### Brief

Checks if a standard stream is connected to a terminal screen (TTY).

#### Parameters

- `stream`: the stream to be checked.

#### Return Values

A boolean that indicates if the stream is a TTY.

#### Examples

```c
/* Outputs if stdin is a TTY. */
printf(":: Input  : %d.\n", tdk_isTTY(tdk_Stream_Input));
/* Outputs if stdout is a TTY. */
printf(":: Output : %d.\n", tdk_isTTY(tdk_Stream_Output));
/* Outputs if stderr is a TTY. */
printf(":: Error  : %d.\n", tdk_isTTY(tdk_Stream_Error));
```

### `tdk_beep` Function

#### Declaration

```c
void tdk_beep(void);
```

#### Brief

Emits a beep sound. The sound, volume and output device are affected by the
hardware and the terminal and operating system settings.

#### Examples

```c
/* Emits a beep sound. */
tdk_beep();
```

### `tdk_clear` Function

#### Declaration

```c
void tdk_clear(enum tdk_CleaningRegion region);
```

#### Brief

Clears a region of the terminal screen.

#### Parameters

- `region`: the region to be clean.

#### Examples

```c
/* Clears the whole screen. */
tdk_clear(tdk_CleaningRegion_Screen);
/* Clears the cursor line. */
tdk_clear(tdk_CleaningRegion_CursorLine);
```

### `tdk_setAlternateScreen` Function

#### Declaration

```c
void tdk_setAlternateScreen(int isToEnable);
```

#### Brief

Sets the alternate screen.

#### Parameters

- `isToEnable`: a boolean that indicates if the alternate screen should be
  enabled or disabled. Enabling the alt screen while it is already enabled will
  reset it.

#### Examples

```c
/* Opens the alternate screen. */
tdk_setAlternateScreen(1);
/* Outputs a cool message. */
puts("Here Are Dragons!");
/* Freezes the user inside of the screen until the Enter key gets pressed. */
puts("-- Press the Enter key to exit ---");
getchar();
/* Closes the alternate screen. */
tdk_setAlternateScreen(0);
```

### `tdk_setCursorPosition` Function

#### Declaration

```c
void tdk_setCursorPosition(int column, int line);
```

#### Brief

Sets the cursor position within the screen boundaries.

#### Parameters

- `column`: the column position to be set.
- `line`: the line position to be set.

#### Examples

```c
/* Moves the cursor to (column = 0, line = 0). */
tdk_setCursorPosition(0, 0);
/* Moves the cursor to (column = 5, line = 1). */
tdk_setCursorPosition(5, 1);
```

### `tdk_setTitle` Function

#### Declaration

```c
void tdk_setTitle(const char *title);
```

#### Brief

Sets the name show in title/tab bars.

#### Parameters

- `title`: the name to be set.

#### Examples

```c
/* Sets the application title. */
tdk_setTitle("My Application");
```
