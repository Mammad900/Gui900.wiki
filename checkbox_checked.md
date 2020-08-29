# <pre>checkbox_checked[page][index]</pre>

## Summary

Returns true if a check-box is checked

## Parameters

1. Page (`int`) : The number of the page which contains the check-box
2. Index (`int`) : The index of the check-box relative to the page

## Returns

True if the check-box is checked. False if it was not checked.

## Example

```c++
void loop(){
    checkPage();
    if(checkbox_checked[0][0]){ // First
        digitalWrite(LED_BUILTIN,HIGH);
    }
    else{
        digitalWrite(LED_BUILTIN,LOW);
    }
}
```

### Output

When the check-box is checked, the built-in LED is on. Else, the LED is off
