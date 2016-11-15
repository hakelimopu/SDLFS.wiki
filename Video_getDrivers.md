# Video.getDrivers (function)

## Purpose

Grabs all of the information about all display adapters and all of their current, desktop, and available display modes.  Calls a number of SDL functions.

[SDL Wiki: SDL_GetNumVideoDrivers](https://wiki.libsdl.org/SDL_GetNumVideoDrivers) | [SDL Wiki: SDL_GetVideoDriver](https://wiki.libsdl.org/SDL_GetVideoDriver)

## Parameters

None.

## Return Value

A string list.

## Usage

```
let drivers = Video.getDrivers()
```

## Notes

It has been tested. It spits out a list of strings. Presumably, you can use these with the [Video](Video_Video) type to initialize a particular video driver.