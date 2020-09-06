The buttons are clickable [rounded] squares with text in the middle of them and are the most common elements.

![](https://github.com/Mammad900/Arduino-TFT-GUI-library/raw/master/extras/button.jpg)

They can do some code if they are clicked, either repeatedly or once.

They do not need to have a background (background is actually removed by setting it's color to the same as page background color) and do not need to have text. (by setting it's value to `""`).

Buttons can be dynamically modified using [modifier functions](https://github.com/Mammad900/Arduino-TFT-GUI-library/wiki#modification). You do not need to check for changes, They will not do anything if new property value is the same as the old one.

Using some tricks, they can also become toggle buttons! Look at this example:

```c++
int page=0,index=0; // Change these values
bool state=false; // Initial value
if(button_pressed[page][index]){
    if(state){ // It was on and should turn off
        state=!state;
        changeButtonProperty(page,index,BACK_COLOR,page_backColors[page]); // Make background color transparent
        changeButtonProperty(page,index,TEXT_COLOR,TFT_RED); // Change text color to red

        // Code when toggle-button turns off

    }
    else{      // It was off and should turn on
        state=!state;
        changeButtonProperty(page,index,BACK_COLOR,TFT_RED); // Change text color to red
        changeButtonProperty(page,index,TEXT_COLOR,page_backColors[page]); // Make background color transparent

        // Code when toggle-button turns on

    }
    while(button_pressed[page][index])checkPage(); // wait for release
}
```

[API reference for buttons](https://github.com/Mammad900/Arduino-TFT-GUI-library/wiki#buttons)
