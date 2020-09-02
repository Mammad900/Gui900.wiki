# <pre>changeCheckBoxChecked(page, index, value)</pre>

## Summary

Checks or unchecks a check-box.

## Parameters

1. Page (`int`) : The number of the page which contains the check-box
2. Index (`int`) : Index of the check-box relative to it's containing page.
3. Value (`bool`) : If true, the check-box will have a tick; if false, it wont have a tick.

## Returns

Nothing

## Example

```c++
void remoteControlRecieved(int code){
    if(code==CODE_ENERGY_SAVING_ON){
        changeCheckBoxChecked(PAGE_SETTINGS,ENERGY_SAVING_ENABLE,true);
        energySaverOn();
    }
    if(code==CODE_ENERGY_SAVING_OFF){
        changeCheckBoxChecked(PAGE_SETTINGS,ENERGY_SAVING_ENABLE,false);
        energySaverOff();
    }
}
```

### Output

When energy saving is toggled using the remote control, the check-box is synced with the settings.

## Source

```c++
void changeCheckBoxChecked(int page,int i,bool val){
    if (checkbox_checked[page][i] != val) {
        HCT
        checkbox_checked[page][i] = val;
        if (CurrentPage == page){
            uint16_t X           = checkbox_Xpos      [CurrentPage][i]; // X
            uint16_t Y           = checkbox_Ypos      [CurrentPage][i]; // Y
            uint16_t size        = checkbox_size      [CurrentPage][i]; // Get height
            bool checked         = checkbox_checked   [CurrentPage][i];
            uint16_t checkColor  = checkbox_checkColor[CurrentPage][i];
            uint16_t boxColor    = checkbox_boxColor  [CurrentPage][i];
            // Draw the check mark
            int Third=size/3;
            tft.drawLine(X+2    ,Y+(Third*2),X+Third ,Y+size-2,(checked)?checkColor:boxColor);
            tft.drawLine(X+Third,Y+size-2   ,X+size-2,Y+1     ,(checked)?checkColor:boxColor);
        }
    }
}
```

**Note: `HCT` is a macro for making the rest of the library aware that something has changed.**
