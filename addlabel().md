# <pre>addlabel(page, X, Y, text, textcolor, font, texSizeX, textSizeY, enabled, visible )</pre>

## Summary

Adds a label to the application user interface.

## Parameters

1. Page (`int`) : The number of the page which contains the new label
2. X (`unsigned int`) : The X coordinate of the new label in pixels. You can use `CENTER` or `RIGHT` too.
3. Y (`unsigned int`) : The Y coordinate of the new label in pixels. You can use `CENTER` or `RIGHT` too.
4. text (`String`) : The new label's content
5. textcolor (`unsigned int`) : A 16-bit number representing the text (foreground) color of the label
6. font (`const GFXfont*`) : pointer to an Adafruit GFX font object. Use `NULL` for classic 5*8 font, or `&<font name>`
7. textSizeX (`byte`) _optional_: Text X size to be used in `tft.setTextSize()`. It causes text to be blocky (because fonts are raster). If you don't want that, use a bigger font. Default: `1`
8. textSizeX (`byte`) _optional_: Text Y size to be used in `tft.setTextSize()`. It causes text to be blocky (because fonts are raster). If you don't want that, use a bigger font. Default: `1`
9. enabled (`bool`) _optional_: If `false`, the label is darkened. Default: `true`
10. visible (`bool`) _optional_: If `false`, the label is hidden (not shown). Default: `true`

## Returns

The index of the new label

## Examples

```c++
addButton(PAGE_MAIN,CENTER,0,"Welcome",TFT_WHITE); // A white 'Welcome' in top center of the page with classic font
addButton(PAGE_MAIN,CENTER,CENTER,"Loading...",TFT_BLACK,&FreeBigFont); // A black 'Loading...' in the middle of the page with a big font
```
