# <pre>changeBrightness(value)</pre>

## Summary

Dynamically changes the brightness of the TFT screen using backlight control

## Parameters

1. Brightness (`byte`) : The new brightness, from 0 to 255

## Returns

Nothing

## Example

```c++
void loop(){
    checkPage();
    int value=getSliderValue(PAGE_SLIDER,SLIDER_BRIGHTNESS);
    changeBrightness(value);
}
```

## Source

```c++
// Changes the brightness of the TFT screen using backlight control
void changeBrightness(byte value){
    brightness=value; // Update brightness var
    analogWrite(BACKLIGHT_PIN,brightness*BC); // Write to the backlight pin
}
```
