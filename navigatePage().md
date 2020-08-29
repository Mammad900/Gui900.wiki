# <pre>navigatePage( page )</pre>

## Summary

Navigate from one page to another (changes the currently shown page)

## Parameters

1. Page (`int`) : The number of the target page to navigate to

## Returns

Nothing

## Example

```c++
if(button_pressed[PAGE_SETTINGS][BUTTON_BACK]){
    navigatePage(PAGE_HOME);
}
```

### Output

When you click 'back' button in the settings page, it will go to the main page.
