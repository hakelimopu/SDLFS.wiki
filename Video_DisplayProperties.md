# Video.DisplayProperties

## Purpose

Contains information about currently available display adapters.

[SDL Wiki: SDL_DisplayMode](https://wiki.libsdl.org/SDL_DisplayMode)

## Fields 

| Field | Type | Meaning |
| --- | --- | --- |
| Index | int | Display index |
| Name | string | Display name |
| Bounds | [Rectangle](Geometry_Rectangle) | Rectangle containing the coordinates of the display |
| DPI | [DisplayDPI](Video_DisplayDPI) option | DPI information for the display (if available) |
| CurrentMode | [DisplayMode](Video_DisplayMode) | Current display mode |
| DesktopMode | [DisplayMode](Video_DisplayMode) | Desktop display mode |
| AvailableModes | [DisplayMode](Video_DisplayMode) list | List of available display modes |
