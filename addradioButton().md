# <pre>addradioButton(page, X, Y, text, group, size, checked, checkColor, textColor, boxColor, boxBorder, enabled, visible )</pre>

## Summary

Adds a radio-button to the application user interface.

## Parameters

1. Page (`int`) : The number of the page which contains the new radio-button
2. X (`unsigned int`) : The X position of the new radio-button in pixels
3. Y (`unsigned int`) : The Y position of the new radio-button in pixels
4. text (`String`) : Text shown beside the box
5. group (`int`) _optional_: The group number for the new radio-button. Groups do not need registration. Default: 0
6. size (`int`) _optional_ : One of the constants listed later to be used as the size of the radio-button Default: `SIZE12PT28PX`
7. checked (`bool`) _optional_: If `true`, the radio-button is checked. Default: `false`
8. checkColor (`unsigned int`) _optional_: A 16-bit number representing the color for the tick. Default: black (`TFT_BLACK`)
9. textColor (`unsigned int`) _optional_: A 16-bit number representing the text color of the radio-button. Default: white (`TFT_WHITE`)
10. boxColor (`unsigned int`) _optional_: A 16-bit number representing the background color for the box. Default: white (`TFT_WHITE`)
11. boxBorder (`unsigned int`) _optional_: A 16-bit number representing the border color for the box. Default: black (`TFT_BLACK`)
12. enabled (`bool`) _optional: If `false`, the radio-button is darkened. Default: `true`
13. visible (`bool`) _optional_: If `false`, the radio-button is hidden (invisible). Default: `true`

### Values for Size

* `SIZE9PT18PX` or `18`: 9pt (`FreeSans9pt7b`) text and 18px box
* `SIZE12PT28PX` or `28`: 12pt (`FreeSans12pt7b`) text and 28px box
* `SIZE18PT42PX` or `42`: 18pt (`FreeSans18pt7b`) text and 42px box
* `SIZE24PT56PX` or `42`: 24pt (`FreeSans24pt7b`) text and 56px box

<!-- See [this](https://github.com/Mammad900/Arduino-TFT-GUI-library/wiki/radio-button-properties#size) -->

## Returns

The index of the new radio-button

## Notes

If you give `true` for `checked` and there is already a selected radio-button with the same group as the new one, it will no longer be selected. See this example:

```c++
int radio_one = addradioButton(0, 10, 10, "One", 0 /*Group 0*/, SIZE12PT28PX, true /*checked*/);
int radio_two = addradioButton(0, 10, 10, "Two", 0 /*Group 0*/, SIZE12PT28PX, true /*checked*/); // it's group-mate, radio_one was checked, and two radio-buttons with the same group cannot be checked simultaneously.

radioButton_checked[0][radio_one] // false
```
