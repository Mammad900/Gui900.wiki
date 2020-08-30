# <pre>getSliderValue(page, i, min, max)</pre>

## Summary

Gets the value of a slider.

## Parameters

1. page (`int`) : The number of the page which contains the slider
2. i (`int`) : The index of the button relative to it's container page
3. min (`int`) _optional_ _deprecated_: The value given in `addslider()` as minimum
4. max (`int`) _optional_ _deprecated_: The value given in `addslider()` as maximum

## Returns

The value of the slider

## Example

```c++
void loop(){
    checkPage();
    int value = getSliderValue(PAGE_MAIN, BACKLIGHT_INTETSITY_SLIDER,0,255);
    analogWrite(5,value);
}
```

### Output

PWM value on pin 5 is synced with the slider value

## Source

```c++
int getSliderValue(uint16_t page,uint16_t i,int min,int max){
    //// DEPRECATED DEPRECATED DEPRECATED DEPRECATED DEPRECATED DEPRECATED ////
    return map(slider_value[page][i],                               // Input value
                0,                                                   // Input minimum
                slider_width[page][i] - slider_thumb_width[page][i], // Input maximum
                min,                                                 // Output minimum
                max);                                                // Output maximum
}
int getSliderValue(uint16_t page,uint16_t i){
    return map(slider_value[page][i],                               // Input value
                0,                                                   // Input minimum
                slider_width[page][i] - slider_thumb_width[page][i], // Input maximum
                slider_min[page][i],                                 // Output minimum
                slider_max[page][i]);                                // Output maximum
}
```
