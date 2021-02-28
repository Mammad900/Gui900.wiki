# Features

* **Support for multi-page programs**  
  You can add as many as 32767 pages
* **Support for button, label, check-box, slider and radio-button**
* **Ability to include another sketch in the program (experimental)**  
  Just paste the code of the second sketch, rename the functions and variables to avoid conflicts, and call `runsketch(setup,loop)`
* **Flexibility**  
  You can customize almost everything of the elements.  
  There are a lot of optional things.
* **Automatic font size for buttons**  
  Font size will automatically calculated to fit into the button
* **Screen time-out**  
  TFT screen will turn off after inactivity to reduce power usage and avoid image persistance (optional)
* **Ease of use**  
  Almost every action only needs one function call, and some of them are automatically done.  
  And only one configuration is needed for most of the modules (Multi-page, buttons, check-boxes, sliders, screen-timeout, screen brightness, fonts, screen-off animation, touch)

# Installation

1. Reference the library file (library.ino) in your project (e.g. `#include "library.ino"`)
2. Copy the contents of config.ino to your sketch **(BEFORE THE `#include` STATEMENT)**
3. Adjust the constants specific to your project.

# Reference

## Main

[`start()`](https://github.com/Mammad900/Gui900/wiki/start()): Inits the TFT screen and draws page 0  
[`navigatePage()`](https://github.com/Mammad900/Gui900/wiki/navigatePage()): Used to navigate between pages  
[`checkPage()`](https://github.com/Mammad900/Gui900/wiki/checkPage()): Call regularly to make your application responsible to touches

## Elements

### [Buttons](https://github.com/Mammad900/Gui900/wiki/Buttons)

[**Properties**](https://github.com/Mammad900/Gui900/wiki/Button-properties)

[`addbutton()`](https://github.com/Mammad900/Gui900/wiki/addbutton()): Adds a new button  
[`button_pressed[page][index]`](https://github.com/Mammad900/Gui900/wiki/button_pressed): Indicates whether a button is pressed

#### Modification

[`changeButtonProperty()`](https://github.com/Mammad900/Gui900/wiki/changeButtonProperty()): Modifies a button

### Labels

[**Properties**](https://github.com/Mammad900/Gui900/wiki/Label-properties)

[`addlabel()`](https://github.com/Mammad900/Gui900/wiki/addlabel()): Adds a new label

#### Modification

[`changeLabelXPos()`](https://github.com/Mammad900/Gui900/wiki/changeLabelXPos()): Changes the X position of a label  
[`changeLabelYPos()`](https://github.com/Mammad900/Gui900/wiki/changeLabelYPos()): Changes the Y position of a label  
[`changeLabelText()`](https://github.com/Mammad900/Gui900/wiki/changeLabelText()): Changes the text of a label  
[`changeLabelTextColor()`](https://github.com/Mammad900/Gui900/wiki/changeLabelTextColor()): Changes the color of a label  
[`changeLabelFont()`](https://github.com/Mammad900/Gui900/wiki/changeLabelFont()): Changes the font object used when drawing a label  
[`changeLabelEnabled()`](https://github.com/Mammad900/Gui900/wiki/changeLabelEnabled()): Disables or enables a label  
[`changeLabelVisible()`](https://github.com/Mammad900/Gui900/wiki/changeLabelVisible()): Shows or hides a label  
[`changeLabelTextSize()`](https://github.com/Mammad900/Gui900/wiki/changeLabelTextSize()): Changes the zoom of a label (but makes it blocky, because it 'zoom's a raster font)

### Check-boxes

[**Properties**](https://github.com/Mammad900/Gui900/wiki/Check-box-properties)

[`addcheckBox()`](https://github.com/Mammad900/Gui900/wiki/addcheckBox()): Adds a new check-box  
[`checkbox_checked[page][index]`](https://github.com/Mammad900/Gui900/wiki/checkbox_checked): Indicates whether a check-box is checked

#### Modification

[`changeCheckBoxXPos()`](https://github.com/Mammad900/Gui900/wiki/changeSliderXPos()): Moves a check-box to left or right  
[`changeCheckBoxYPos()`](https://github.com/Mammad900/Gui900/wiki/changeCheckBoxYPos()): Moves a check-box to up or down  
[`changeCheckBoxText()`](https://github.com/Mammad900/Gui900/wiki/changeCheckBoxText()): Changes the text shown beside the check-box  
[`changeCheckBoxSize()`](https://github.com/Mammad900/Gui900/wiki/changeCheckBoxSize()): Makes a check-box bigger or smaller  
[`changeCheckBoxCheckColor()`](https://github.com/Mammad900/Gui900/wiki/changeCheckBoxCheckColor()): Changes the tick color of a check-box  
[`changeCheckBoxTextColor()`](https://github.com/Mammad900/Gui900/wiki/changeCheckBoxTextColor()): Changes the text color of a check-box  
[`changeCheckBoxBoxColor()`](https://github.com/Mammad900/Gui900/wiki/changeCheckBoxBoxColor()): Changes the box background color of a check-box  
[`changeCheckBoxBoxBorderColor()`](https://github.com/Mammad900/Gui900/wiki/changeCheckBoxBoxBorderColor()): Changes the box border color of a check-box  
[`changeCheckBoxChecked()`](https://github.com/Mammad900/Gui900/wiki/changeCheckBoxChecked()): Checks or unchecks the check-box  
[`changeCheckBoxEnabled()`](https://github.com/Mammad900/Gui900/wiki/changeCheckBoxEnabled()): Enables or disables the check-box  
[`changeCheckBoxVisible()`](https://github.com/Mammad900/Gui900/wiki/changeCheckBoxVisible()): Shows or hides the check-box

### Sliders

[**Properties**](https://github.com/Mammad900/Gui900/wiki/Slider-properties)

[`addslider()`](https://github.com/Mammad900/Gui900/wiki/addslider()): Adds a new slider  
[`getSliderValue()`](https://github.com/Mammad900/Gui900/wiki/getSliderValue()): Gets the value of a slider

#### Modification

These functions have [their specific page](https://github.com/Mammad900/Gui900/wiki/Slider-modifier-functions) as they are a lot.

### Radio-buttons

[`addradioButton()`](https://github.com/Mammad900/Gui900/wiki/addradioButton()): Adds a new radio-button  
[`radioButton_checked[page][index]`](https://github.com/Mammad900/Gui900/wiki/radioButton_checked): Indicates whether a radio-button is selected

#### Modification

[`selectRadioButton()`](https://github.com/Mammad900/Gui900/wiki/selectRadioButton()): Selects a radio button, as if it was clicked.

## Other functions

[`changeBrightness()`](https://github.com/Mammad900/Gui900/wiki/changeBrightness()): Dims or brightens the screen  
[`Centre()`](https://github.com/Mammad900/Gui900/wiki/Centre()): Calculates the required position to center-align an object  
[`calculateListY()`](https://github.com/Mammad900/Gui900/wiki/calculateListY()): Calculates the Y position of a button in a list of buttons  
[`inRegion()`](https://github.com/Mammad900/Gui900/wiki/inRegion()): Returns true if the given coordinate is inside a given range  
[`Touch_getXY()`](https://github.com/Mammad900/Gui900/wiki/Touch_getXY()): Reads touch  
[`dim()`](https://github.com/Mammad900/Gui900/wiki/dim()): Dims an rgb565 color  
`Reset()`: Software-resets the Arduino board. Has no parameters and returns nothing
