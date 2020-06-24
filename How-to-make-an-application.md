To make an application using this library, you have to:
* In setup():
  1. [Reference the library and configure it](../wiki/)
  2. Build the pages using `addbutton()`, `addlabel()`, `addcheckBox()` and `addslider`
  3. Call `start()` to init the TFT screen and render the first page
* In loop():
  4. Call `checkPage()` to make the application responsive
  5. Check element states and respond to changes if needed