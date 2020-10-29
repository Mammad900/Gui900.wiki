# <pre>changeSliderMaximum( page, index, value, changeOther)</pre>

## Summary

Changes the maximum acceptable value for a slider (a slider's value is equal to it's maximum if it is in it's thumb is in the rightmost position)

## Parameters

1. page (`int`) : The number of the page that contains the new slider
2. index (`int`) : The index of the slider relative to it's page
3. value (`int`) : The new maximum
4. changeOther (`bool`) _optional_: If `false`, the new maximum will be equal to the value if it is less than the value. If `true`, value will be changed so it wont be more than the new maximum. Default: `false`

## Returns

The constrained maximum (if it is)

## Notes

If the new maximum is less than value, this function may do different things depending on what changeOther (parameter) is.

If it is `false`, the new maximum will be equal to the value if it is less than the value. If it is `true`, value will be changed so it wont be more than the new maximum. Default: `false`
