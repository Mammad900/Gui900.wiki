# <pre>inRegion(Y, Bot, Top, X, Left, Right)</pre>

## Summary

Checks if a given point is in a given range.

## Parameters

1. Y (`int`) : Y position of the point
2. Bot (`int`) : Y position + height of the range
3. Top (`int`) _optional_: Y position of the range. Default: 0
4. X (`int`) _optional_: X position of the point. Default: 120
5. Left (`int`) _optional_: X position of the range. Default: 0
6. Right (`int`) _optional_: X position + width of the range. Default: TFT width

## Returns

True if the point was in the range, false if it was out of the range.

## Source

```c++
bool inRegion(int Y, int Bot, int Top, int X, int Left, int Right) {
    if(Right==AUTO){
        Right=tft.height();
    }
    if ((
        X >= Left &&
        X <= Right &&
        Y >= Top &&
        Y <= Bot ))
    {
        return true;
    }
  else return false;
}
```
