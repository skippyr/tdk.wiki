## Colors

Terminals support a range of colors defined by the ANSI standard. They have
started with only 8 colors but that number has increased over time until it
reaches 256. With the advent of truecolor support, modern terminals can now use
any color of the RGB spectrum as well.

The first 8 colors of the 256 colors palette are the one with best
compatibility: as both old and modern terminals can display them. They are also
the only ones with names and they are catalogued in TDK's `tdk_Color` enum.

You can modify the colors of the foreground and background. For those, TDK refer
as "layers" and those are catalogued in TDK's `tdk_Layer` enum.

Custom colors can be applied by using TDK's functions: `tdk_set256Color`,
`tdk_setHEXColor` and `tdk_setRGBColor`.

## Brightness

The brightness of the foreground color can be customized by using TDK's
`tdk_setBrightness` function. Available brightness are catalogued in TDK's
`tdk_Brightness` enum.

## Effects

Terminals support a range of effects defined by the ANSI standard. The effects
with best compatibility is defined in TDK's `tdk_Effect` enum. You can set an
effect using TDK's `tdk_setEffect` function.

## Cursor

The terminal cursor can have its shape and visibility customized. Available
shapes are catalogued in TDK's `tdk_CursorShape` enum. You can customize it by
using TDK's functions: `tdk_setCursorShape` and `tdk_setCursorVisibility`.

## Enums

### `tdk_Brightness` Enum

#### Declaration

```c
enum tdk_Brightness {
  tdk_Brightness_Default = 22,
  tdk_Brightness_Bold = 1,
  tdk_Brightness_Dim
};
```

#### Brief

A collection of the available brightness for the foreground color.

- `tdk_Brightness_Default`: the default brightness: used for resets.
- `tdk_Brightness_Bold`: the bold brightness: it may be rendered as bold and/or
  with light colors. If in bold, it may require the use of a font with bold
  style.
- `tdk_Brightness_Dim`: the dim brightness: it may be rendered with faded
  colors.

### `tdk_Color` Enum

#### Declaration

```c
enum tdk_Color {
  tdk_Color_Default = -1,
  tdk_Color_Black,
  tdk_Color_Red,
  tdk_Color_Green,
  tdk_Color_Yellow,
  tdk_Color_Blue,
  tdk_Color_Magenta,
  tdk_Color_Cyan,
  tdk_Color_White
};
```

#### Brief

A collection of the colors with best compatibility. It contains the 8 first
colors of the 256 colors palette plus one for resets.

- `tdk_Color_Default`: the default color: used for resets.
- `tdk_Color_Black`: the black color.
- `tdk_Color_Red`: the red color.
- `tdk_Color_Green`: the green color.
- `tdk_Color_Yellow`: the yellow color.
- `tdk_Color_Blue`: the blue color.
- `tdk_Color_Magenta`: the magenta color.
- `tdk_Color_Cyan`: the cyan color.
- `tdk_Color_White`: the white color.

### `tdk_CursorShape` Enum

#### Declaration

```c
enum tdk_CursorShape {
  tdk_CursorShape_Default,
  tdk_CursorShape_BlinkingBlock,
  tdk_CursorShape_Block,
  tdk_CursorShape_BlinkingUnderline,
  tdk_CursorShape_Underline,
  tdk_CursorShape_BlinkingBar,
  tdk_CursorShape_Bar
};
```

A collection of the available cursor shapes.

- `tdk_CursorShape_Default`: the default shape: used for resets.
- `tdk_CursorShape_BlinkingBlock`: the blinking variant of the block shape.
- `tdk_CursorShape_Block`: the regular variant of the block shape.
- `tdk_CursorShape_BlinkingUnderline`: the blinking variant of the underline
  shape.
- `tdk_CursorShape_Underline`: the regular variant of the underline shape.
- `tdk_CursorShape_BlinkingBar`: the blinking variant of the bar shape.
- `tdk_CursorShape_Bar`: the regular variant of the bar shape.

### `tdk_Effect` Enum

#### Declaration

```c
enum tdk_Effect {
  tdk_Effect_Italic = 1 << 3,
  tdk_Effect_Underline = 1 << 4,
  tdk_Effect_Blinking = 1 << 5,
  tdk_Effect_Reverse = 1 << 7,
  tdk_Effect_Conceal = 1 << 8
};
```

#### Brief

A collection of the effects with best compatibility

- `tdk_Effect_Italic`: the italic effect: it makes the text curly. It may
  require the use of a font with italic style.
- `tdk_Effect_Underline`: the underline effect: it draws a horizontal line below
  the text.
- `tdk_Effect_Blinking`: the blinking effect: it makes the text blink
  indefinitely over time.
- `tdk_Effect_Reverse`: the reverse effect: it swaps the foreground and
  background colors.
- `tdk_Effect_Conceal`: the conceal effeect: it makes the text almost invisible.

### `tdk_Layer` Enum

#### Declaration

```c
enum tdk_Layer {
  tdk_Layer_Foreground = 3,
  tdk_Layer_Background
};
```

#### Brief

A collection of the layers a color can be applied on.

- `tdk_Layer_Foreground`: the foreground layer.
- `tdk_Layer_Background`: the background layer.

## Functions

### `tdk_set256Color` Function

#### Declaration

```c
void tdk_set256Color(enum tdk_Layer layer, int color);
```

#### Brief

Sets a color of the 256 colors palette in a specific layer. If the color is
not supported by the terminal in use, it will not get applied.

#### Parameters

- `layer`: the layer where it will be applied on.
- `color`: The color to be applied. It can be a value of `tdk_Color` enum or one
  in range `0` to `255`.

#### Examples

```c
/* Sets red as the foreground color. */
tdk_set256Color(tdk_Layer_Foreground, tdk_Color_Red);
/* Sets yellow as the background color. */
tdk_set256Color(tdk_Layer_Background, tdk_Color_Yellow);
/* Resets the foreground color. */
tdk_set256Color(tdk_Layer_Foreground, tdk_Color_Default);
/* Resets the background color. */
tdk_set256Color(tdk_Layer_Background, tdk_Color_Default);
```

### `tdk_setCursorShape` Function

#### Declaration

```c
void tdk_setCursorShape(enum tdk_CursorShape shape);
```

#### Brief

Sets the cursor shape.

#### Parameters

- `shape`: the shape to be set.

#### Examples

```c
/* Sets the underline cursor shape. */
tdk_setCursorShape(tdk_CursorShape_Underline);
/* Resets the cursor shape. */
tdk_setCursorShape(tdk_CursorShape_Default);
```

### `tdk_setCursorVisibility` Function

#### Declaration

```c
void tdk_setCursorVisibility(int isToBeVisible);
```

#### Brief

Sets the cursor visibility.

#### Parameters

- `isToBeVisible`: a boolean that indicates if the cursor should be visible or
  invisible.

#### Examples

```c
/* Makes the cursor invisible. */
tdk_setCursorVisibility(0);
/* Makes the cursor visible. */
tdk_setCursorVisibility(1);
```

### `tdk_setEffect` Function

#### Declaration

```c
void tdk_setEffect(enum tdk_Effect effect, int isToEnable);
```

#### Brief

Sets one or multiple effects.

#### Parameters

- `effect`: one or multiple effects to be applied. Effects must be concatenated
  by using the bitwise OR (`|`) operator.
- `isToEnable`: a boolean that indicates if the effects should be enabled or
  disabled.

#### Examples

```c
/* Enables the italic and blinking effects. */
tdk_setEffect(tdk_Effect_Italic | tdk_Effect_Blinking, 1);
/* Disables the italic effect. */
tdk_setEffect(tdk_Effect_Italic, 0);
```

### `tdk_setHEXColor` Function

#### Declaration

```c
void tdk_setHEXColor(enum tdk_Layer layer, int hex);
```

#### Brief

Sets a HEX color in a specific layer. It requires truecolor support.

#### Parameters

- `layer`: the layer where it will be applied on.
- `hex`: the color to be applied. It must be a value in range `0x0` to
  `0xffffff`.

#### Examples

```c
/* Sets red as the foreground color. */
tdk_setHEXColor(tdk_Layer_Foreground, 0xff0000);
/* Sets yellow as the background color. */
tdk_setHEXColor(tdk_Layer_Background, 0xffff00);
```

### `tdk_setRGBColor` Function

#### Declaration

```c
void tdk_setRGBColor(enum tdk_Layer layer, int red, int green, int blue);
```

#### Brief

Sets an RGB color in a specific layer. It requires truecolor support.

#### Parameters

- `layer`: the layer where it will be applied on.
- `red`: the red component of the color. It must be a value in range `0` to
  `255`.
- `green`: the green component of the color. It must be a value in range `0` to
  `255`.
- `blue`: the blue component of the color. It must be a value in range `0` to
  `255`.

#### Examples

```c
/* Sets red as the foreground color. */
tdk_setRGBColor(tdk_Layer_Foreground, 255, 0, 0);
/* Sets yellow as the background color. */
tdk_setRGBColor(tdk_Layer_Background, 255, 255, 0);
```
