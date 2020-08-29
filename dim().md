# <pre>dim(color)</pre>

## Summary

Dims an RGB565 color

## Parameters

1. color (`uint16_t`) : The color to dim

## Returns

A new color with half r,g,b values.

## Examples

```c++
dim(TFT_GREEN) // Returns dark green
```

## Source

```c++
uint16_t dim(uint16_t color){ 
      int R = ((color & 0xF800) >> 9);  // Get half of Red
      int G = ((color & 0x7E0) >> 4);   // Get half of green
      int B = ((color & 0x1F) << 2);    // Get half of blue
      return tft.color565(R, G, B); //Re-assemble the color
}
```
