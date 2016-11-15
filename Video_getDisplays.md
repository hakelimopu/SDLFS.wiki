# Video.getDisplays (function)

## Purpose

Grabs all of the information about all display adapters and all of their current, desktop, and available display modes.  Calls a number of SDL functions.

[SDL Wiki: SDL_GetNumVideoDisplays](https://wiki.libsdl.org/SDL_GetNumVideoDisplays) | [SDL Wiki: SDL_GetDisplayBounds](https://wiki.libsdl.org/SDL_GetDisplayBounds) | [SDL Wiki: SDL_GetDisplayName](https://wiki.libsdl.org/SDL_GetDisplayName) | [SDL Wiki: SDL_GetDisplayDPI](https://wiki.libsdl.org/SDL_GetDisplayDPI) | 
[SDL Wiki: SDL_GetNumDisplayModes](https://wiki.libsdl.org/SDL_GetNumDisplayModes) | [SDL Wiki: SDL_GetDisplayMode](https://wiki.libsdl.org/SDL_GetDisplayMode) | [SDL Wiki: SDL_GetCurrentDisplayMode](https://wiki.libsdl.org/SDL_GetCurrentDisplayMode) | [SDL Wiki: SDL_GetDesktopDisplayMode](https://wiki.libsdl.org/SDL_GetDesktopDisplayMode)

## Parameters

None.

## Return Value

A [DisplayProperties](Video_DisplayProperties) list.

## Usage

```
let displays = Video.getDisplays()
```

## Notes

