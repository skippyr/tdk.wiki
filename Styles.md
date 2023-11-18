In this page, you will learn about terminal styles and how you can use TDK
to apply custom ones in your applications.

# Colors & Layers

Terminals support a range of colors defined by the ANSI standard. They have
started with only 8 colors but that number has increased over time until it
reaches 256. With the advent of *truecolor* support, modern terminals can now
use any color of the RGB spectrum as well.

## `CLR` enum

The first 8 colors of the 256 colors palette are the one with best
compatibility: as both old and modern terminals can display them. They are also
the only ones with names. Those are catalogued in TDK's `CLR` (abbreviation for
*Color*) enum:

```c
enum {
	CLR_DFT = -1, /* The default color. Used for resets. */
	CLR_BLK,      /* The black color. */
	CLR_RED,      /* The red color. */
	CLR_GRN,      /* The green color. */
	CLR_YLW,      /* The yellow color. */
	CLR_BLE,      /* The blue color. */
	CLR_MAG,      /* The magenta color. */
	CLR_CYN,      /* The cyan color. */
	CLR_WHT       /* The white color. */
};
```

Each color in this enum contains its respective ANSI value. The only expection
is `CLR_DFT`, which is used for color resets.

## `LYR` enum

In a terminal, you can modify the foreground and background colors. For those
targets, TDK refer as *layers* and those are catalogued in TDK's `LYR`
(abbreviation for *layer*) enum:

```c
enum {
	LYR_FG = 3, /* The foreground layer. */
	LYR_BG      /* The background layer. */
};
```

Each layer in this enum contains its respective ANSI value used in color escape
sequences.

You can change the color of a specific layer using different color formats by
using the following TDK's functions:

## set256clr Function

### Declaration

```c
void set256clr(int lyr, int clr);
```

### Brief

This function sets a color of the 256 colors palette in a specific layer. It can
also be used for resets.

Its name stands for "set 256 color".

### Parameters

- `lyr`: the layer where the color will be applied on. It must be value
         of the `LYR` enum.
- `clr`: the color to be applied. It can be a value of the `CLR` enum or one in
         range `0` to `255`.

If the color is not supported by the terminal in use, it will look like the
color was not applied.

### Examples

```c
set256clr(LYR_FG, CLR_RED); /* Sets red as the foreground color. */
set256clr(LYR_BG, CLR_YLW); /* Sets yellow as the background color. */
set256clr(LYR_FG, 160);     /* Sets the color 160 (red) as the foreground
                               color. */
set256clr(LYR_BG, 214);     /* Sets the color 214 (orange) as the background
                               color. */
set256clr(LYR_FG, CLR_DFT); /* Resets the foreground color. */
set256clr(LYR_BG, CLR_DFT); /* Resets the background color. */
```

## `sethexclr` Function

### Declaration

```c
void sethexclr(int lyr, int hex);
```

### Brief

This function sets a hex color in a specific layer. The color will only get
applied on terminals that have truecolor support.

Its name stands for "set HEX color".

### Parameters

- `lyr`: the layer where the color will be applied on. It must be value
         of the `LYR` enum.
- `hex`: the hex color to be applied, without opacity attributes.

If the color is not supported by the terminal in use, it will look like the
color was not applied.

### Examples

```c
sethexclr(LYR_FG, 0x990101); /* Sets the color #990101 (red) as the foreground
                                color. */
sethexclr(LYR_BG, 0xc76800); /* Sets the color #c76800 (yellow) as the
                                background color. */
```

## `setrgbclr` Function

### Declaration

```c
void setrgbclr(int lyr, int r, int g, int b);
```

### Brief

This function sets an RGB color in a specific layer. The color will only get
applied on terminals that have truecolor support.

Its name stands for "set RGB color".

### Parameters

- `lyr`: the layer where the color will be applied on. It must be value
         of the `LYR` enum.
- `r`: the red component of the color. It must be a value in range `0` to `255`.
- `g`: the green component of the color. It must be a value in range `0` to
       `255`.
- `b`: the blue component of the color. It must be a value in range `0` to
       `255`.

If the color is not supported by the terminal in use, it will look like the
color was not applied.

### Examples

```c
setrgbclr(LYR_FG, 153, 1, 1);   /* Sets the color (153, 1, 1) (red) as the
                                   foreground color. */
setrgbclr(LYR_BG, 199, 104, 0); /* Sets the color (199, 104, 0) (yellow) as the
                                   background color. */
```

# Luminosity

## `LUM` Enum

You can customize the luminosity level of the terminal foreground color.  The
available luminosities are catalogued in TDK's `LUM` (abbreviation for
*luminosity*) enum:

```c
enum {
	LUM_DFT = 22, /* The default luminosity. Used for resets. */
	LUM_STR = 1,  /* The strong luminosity. */
	LUM_WK        /* The weak luminosity. */
};
```

The strong luminosity may be rendered as bold and/or with light colors. The weak
luminosity, also known as *dim*, will make the color slightly faded.

You can change the luminosity by using the following TDK's function:

## `setlum` Function

### Declaration

```c
void setlum(int lum);
```

### Brief

This functions sets the luminosity used by the terminal foreground color.

Its name stands for "set luminosity".

### Parameters

- `lum`: the luminosity to be set. It must be a value of the `LUM` enum.

### Examples

```c
setlum(LUM_STR); /* Sets the strong luminosity. */
setlum(LUM_WK);  /* Sets the weak luminosity. */
setlum(LUM_DFT); /* Resets the luminosity. */
```

# Effects

## `EFF` enum

Terminals support a range of effects defined by the ANSI standard. The effects
with best compatibility is defined in TDK's `EFF` (abbreviation for *effect*)
enum:

```c
enum {
	EFF_ITL = 1 << 3, /* The italic effect. */
	EFF_UND = 1 << 4, /* The underline effect. */
	EFF_BLK = 1 << 5, /* The blinking effect. */
	EFF_REV = 1 << 7, /* The reverse effect. */
	EFF_CON = 1 << 8  /* The conceal effect. */
};
```

Each effect in this enum contains its respective ANSI value as an index for left
bitshift operations. This is required to allow functions to receive multiple
effects as just one parameter value.

Here is the description of each effect:

- `EFF_ITL`: it makes the text look curly. You might need to use a font with
             italics in order to view it. Bitmap terminals may render it using
             a different background instead.
- `EFF_UND`: it draws a horizontal line under the text.
- `EFF_BLK`: it makes the text blink over time.
- `EFF_REV`: it swaps the background and foreground colors.
- `EFF_CON`: it makes the text almost invisible.

You can set effects by using the following TDK's function:

## `seteff` Function

### Declaration

```c
void seteff(int eff, int isenb);
```

### Brief

This function enables/disables one or multiple terminal effects.

Its name stands for "set effect".

### Parameters

- `eff`: one or multiple effects concatenated using the bitwise OR (`|`)
         operator. They must be values of the `EFF` enum.
- `isenb`: a boolean that indicates if the effects should be enabled, if `true`,
           or disabled, if `false`.

If the effect is not supported by the terminal in use, it will look like the
effect was not applied.

### Examples

```c
seteff(EFF_ITL | EFF_BLK, 1); /* Enables italic and blinking effects. */
seteff(EFF_ITL, 0);           /* Disables the italic effect. */
```

# Cursor Style

The terminal cursor can also be customized: by changing its shape and
visibility.

## `SP` Enum

The cursor support a range of different shapes. Those are catalogued in TDK's
`SP` (abbreviation for *shape*) enum:

```c
enum {
	SP_DFT,  /* The default shape. Used for resets. */
	SP_BBLK, /* The blinking variant of the block shape. */
	SP_BLK,  /* The regular variant of the block shape. */
	SP_BUND, /* The blinking variant of the underline shape. */
	SP_UND,  /* The regular variant of the underline shape. */
	SP_BBAR, /* The blinking variant of the bar shape. */
	SP_BAR   /* The regular variant of the bar shape. */
};
```

Each shape in this enum contains its respective ANSI value.

You can set a custom cursor shape and visibility by using the following TDK's
functions:

## `setcursp` Function

### Declaration

```c
void setcursp(int sp);
```

### Brief

This function sets the terminal cursor shape.

Its name stands for "set cursor shape".

### Parameters

- `sp`: the shape to be set. It must be a value of the `SP` enum.

### Examples

```c
setcursp(SP_UND); /* Sets the cursor shape as underline. */
setcursp(SP_DFT); /* Resets the cursor shape. */
```

## `setcurvis` Function

### Declaration

```c
void setcurvis(int isvis);
```

### Brief

Sets the terminal cursor visibility.

Its name stands for "set cursor visibility".

### Parameters

- `isvis`: a boolean that indicates if the cursor should be visible, if `true`,
           or invisible, if `false`.

### Examples

```c
setcurvis(1); /* Makes the cursor visible. */
setcurvis(0); /* Makes the cursor invisible. */
```
