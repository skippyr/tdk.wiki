## Colors

Terminals support a range of colors defined by the ANSI standard. They have
started with only 8 colors but that number has increased over time until it
reaches 256. With the advent of truecolor support, modern terminals can now use
any color of the RGB spectrum as well.

The first 8 colors of the 256 colors palette are the one with best
compatibility: as both old and modern terminals can display them. They are also
the only ones with names and they are catalogued in TDK's `CLR` enum.

You can modify the colors of the foreground and background. For those, TDK refer
as "layers" and those are catalogued in TDK's `LYR` enum.

Custom colors can be applied by using TDK's functions: `set_256_clr`,
`set_hex_clr` and `set_rgb_clr`.

## Luminosity

The luminosity level of the foreground color can be customized by using TDK's
`set_lum` function. Available luminosities are catalogued in TDK's `LUM` enum.

## Effects

Terminals support a range of effects defined by the ANSI standard. The effects
with best compatibility is defined in TDK's `EFF` enum. You can set an effect
using TDK's `set_eff` function.

## Cursor

The terminal cursor can have its shape and visibility customized. Available
shapes are catalogued in TDK's `SP` enum. You can customize it by using TDK's
functions: `set_cur_sp` and `set_cur_vis`.

## Enums

### `CLR` Enum

#### Declaration

```c
enum CLR
{
	CLR_DFT = -1, /* The default color: used for resets. */
	CLR_BLK,      /* The black color. */
	CLR_RED,      /* The red color. */
	CLR_GRN,      /* The green color. */
	CLR_YLW,      /* The yellow color. */
	CLR_BLE,      /* The blue color. */
	CLR_MAG,      /* The magenta color. */
	CLR_CYN,      /* The cyan color. */
	CLR_WHT	      /* The white color. */
};
```

#### Brief

A collection of the first 8 colors of the 256 colors palette plus a color used
for resets. One of these colors can be applied by using TDK's `set_256_clr`
function.

Its name stands for "color".

### `EFF` Enum

#### Declaration

```c
enum EFF
{
	EFF_ITL = 1 << 3, /* The italic effect. */
	EFF_UND = 1 << 4, /* The underline effect. */
	EFF_BLK = 1 << 5, /* The blinking effect. */
	EFF_REV = 1 << 7, /* The reverse effect. */
	EFF_CON = 1 << 8  /* The conceal effect. */
};
```

#### Brief

A collection of the effects with best compatibility. An effect can be applied by
using TDK's `set_eff` function.

Here is the description of each effect:

- `EFF_ITL`: it makes the text look curly. You might need to use a font with
  italics in order to view it. Bitmap terminals may render it using a different
  background instead.
- `EFF_UND`: it draws a horizontal line under the text.
- `EFF_BLK`: it makes the text blink over time.
- `EFF_REV`: it swaps the background and foreground colors.
- `EFF_CON`: it makes the text almost invisible.

Its name stands for "effect".

### `LUM` Enum

#### Declaration

```c
enum LUM
{
	LUM_DFT = 22, /* The default luminosity: used for resets. */
	LUM_STR = 1,  /* The strong luminosity. */
	LUM_WK	      /* The weak luminosity. */
};
```

#### Brief

A collection of the available luminosity levels for the foreground color. They
can be applied by using TDK's `set_lum` function.

Here is a description about each luminosity:

- `LUM_STR`: it is rendered as bold and/or with light colors. If in bold, it
  usually requires the use of a monospaced font with bold style.
- `LUM_WK`: it is rendered with faded colors. It is also known as "dim".

Its name stands for "luminosity".

### `LYR` Enum

#### Declaration

```c
enum LYR
{
	LYR_FG = 3, /* The foreground layer. */
	LYR_BG	    /* The background layer. */
};
```

#### Brief

A collection of the available layers a color can be applied on. You can set
colors by using TDK's functions: `set_256_clr`, `set_hex_clr` and `set_rgb_clr`.

Its name stands for "layer".

### `SP` Enum

#### Declaration

```c
enum SP
{
	SP_DFT,	 /* The default shape: used for resets. */
	SP_BBLK, /* The blinking variant of the block shape. */
	SP_BLK,	 /* The regular variant of the block shape. */
	SP_BUND, /* The blinking variant of the underline shape. */
	SP_UND,	 /* The regular variant of the underline shape. */
	SP_BBAR, /* The blinking variant of the bar shape. */
	SP_BAR	 /* The regular variant of the bar shape. */
};
```

#### Brief

A collection of the available cursor shapes. You can set a custom shape by
using TDK's `set_cur_sp` function.

Its name stands for "shape".

## Functions

### `set_256_clr` Function

#### Declaration

```c
void set_256_clr(int lyr, int clr);
```

#### Brief

Sets a color of the 256 colors palette in a specific layer. It can be used for
resets.

Its name stands for "set 256 color".

#### Parameters

- `lyr`: the layer where the color will be applied on. It must be a value of
  TDK's `LYR` enum.
- `clr`: a color of the 256 colors palette to be applied. It can be a value of
  TDK's `CLR` enum or one in range 0 to 255.

If a color is not supported by the terminal in use, it will not get applied.

#### Examples

```c
set_256_clr(LYR_FG, CLR_RED); /* Sets red as foreground color. */
set_256_clr(LYR_BG, CLR_YLW); /* Sets yellow as background color. */
set_256_clr(LYR_FG, CLR_DFT); /* Resets the foreground color. */
set_256_clr(LYR_BG, CLR_DFT); /* Resets the background color. */
```

### `set_cur_sp` Function

#### Declaration

```c
void set_cur_sp(int sp);
```

#### Brief

Sets a cursor shape.

Its name stands for "set cursor shape".

#### Parameters

- `sp`: the shape to be set. It must be a value of TDK's `SP` enum.

#### Examples

```c
set_cur_sp(SP_UND); /* Sets the underline shape. */
set_cur_sp(SP_DFT); /* Resets the shape. */
```

### `set_cur_vis` Function

#### Declaration

```c
void set_cur_vis(int is_vis);
```

#### Brief

Sets the cursor visibility.

Its name stands for "set cursor visibility".

#### Parameters

- `is_vis`: a boolean that indicates if the cursor should be visible, if `true`,
  or invisible, if `false`.

#### Examples

```c
set_cur_vis(0); /* Makes the cursor invisible. */
set_cur_vis(1); /* Makes the cursor visible. */
```

### `set_eff` Function

#### Declaration

```c
void set_eff(int eff, int is_enb);
```

#### Brief

Sets one or multiple effects.

Its name stands for "set effect".

#### Parameters

- `eff`: one or multiple effects concatenated using the bitwise OR (`|`) to be
  set. It must be a value of TDK's `EFF` enum.
- `is_enb`: a boolean that if the effects should be enabled, if `true`, or
  disabled, if `false`.

#### Examples

```c
set_eff(EFF_ITL | EFF_BLK, 1); /* Enables italic and blinking effect. */
set_eff(EFF_ITL, 0);	       /* Disables italic effect. */
```

### `set_hex_clr` Function

#### Declaration

```c
void set_hex_clr(int lyr, int hex);
```

#### Brief

Sets a HEX color in a specific layer. It only works on terminals with truecolor
support.

Its name stands for "set hex color".

#### Parameters

- `lyr`: the layer where the color will be applied on. It must be a value of
  TDK's `LYR` enum.
- `hex`: the hex color to be applied.

#### Examples

```c
set_hex_clr(LYR_FG, 0xff0000); /* Sets red as foreground color. */
set_hex_clr(LYR_BG, 0xffff00); /* Sets yellow as background color. */
```

### `set_rgb_clr` Function

#### Declaration

```c
void set_rgb_clr(int lyr, int r, int g, int b);
```

#### Brief

Sets an RGB color in a specific layer. It only works on terminals with truecolor
support.

Its name stands for "set rgb color".

#### Parameters

- `lyr`: the layer where the color will be applied on. It must be a value of
  TDK's `LYR` enum.
- `r`: the red component of the color. It must be a value in range 0 to 255.
- `b`: the blue component of the color. It must be a value in range 0 to 255.
- `g`: the green component of the color. It must be a value in range 0 to 255.

#### Examples

```c
set_rgb_clr(LYR_FG, 255, 0, 0);   /* Sets red as foreground color. */
set_rgb_clr(LYR_FG, 255, 255, 0); /* Sets yellow as foreground color. */
```
