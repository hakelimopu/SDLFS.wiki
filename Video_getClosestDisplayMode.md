# Video.getClosestDisplayMode

## Purpose

[SDL Wiki Reference: SDL_GetClosestDisplayMode](https://wiki.libsdl.org/SDL_GetClosestDisplayMode)

Find the "closest" video mode to a given set of dimensions.

Dunno how it really works. 

## Parameters

| Parameter | Type | Purpose |
| --- | --- | --- |
| index | int | Display index |
| mode | [DisplayMode](Video_DisplayMode) | The desired display mode |

## Return Value

A [DisplayMode](Video_DisplayMode)

## Usage

```
let actualMode = Video.getClosestDisplayMode 0 desiredMode
```

## Notes

Untested. Use at your own risk.

In looking at SDL documentation, this should likely return DisplayMode option, because SDL_GetClosestDisplayMode can return NULL.