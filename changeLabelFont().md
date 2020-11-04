# <pre>changeLabelFont(page, index, value)</pre>

## Summary

Changes the font (style) of a label

## Parameters

1. page (`int`) : The number of the page which contains the label
2. index (`int`) : Index of the label relative to it's containing page.
3. value (`const GFXfont*`) : A pointer to an Adafruit GFX font object. Will replace the old font.

## Returns

Nothing

## Example

```cpp
void attention(int Page, int index){
    changeLabelFont(Page,index,&FreeSansBold9pt7b);
    delay(1000);
    changeLabelFont(Page,index,&FreeSans9pt7b);
}
```

### Output

When `attention` is called, the specified label becomes bold for 1 second.

## Source

```cpp
    void changeLabelFont(int page, int i, const GFXfont *val) {
        if (label_font[page][i] != val) {
            HCT
            if (CurrentPage == page) {
                undrawlabel(page, i);
                label_font[page][i] = (GFXfont *)val;
                drawlabel(page, i);
            }
        }
        else
            label_font[page][i] = (GFXfont *)val;
    }
```

**Note: `HCT` is a macro for making the rest of the library aware that something has changed.**
