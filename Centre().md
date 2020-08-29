# <pre>Centre(Length, wid, Left, CHwid)</pre>

## Summary

Calculates the X position for aligning a text (or any object) to center.

It is designed for monospace text, but can be used for any object.

## Parameters

1. Length (`int`) : The number of characters in the text
2. wid (`int`) _optional_: The width of the text container. Default: TFT screen size
3. Left (`int`) _optional_: The X position of the container. Default: 0
4. CHwid (`int`) _optional_: Width of every character. Default: 6 (for `NULL` font)

## Returns

Nothing

## Examples

```c++
// Only Centre() is in the library's API
object.X = Centre(object.width, object.container.width, object.container.X, 1);
```

#### Output

This code aligns an object to center (the object uses another library's API)

-----------------------------------------------------------

### Monospace text example

```c++
int X = Centre(strlen(str)); // str is a c-string
```

## Source

```c++
int Centre(int Length, int wid = AUTO, int Left = 0, int CHwid = 6) {
  if (wid == AUTO)
    wid = tft.width();
  return ((wid / 2) - (Length * CHwid / 2)) + Left;
}
```
