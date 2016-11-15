# Video.DisplayMode (type)

## Purpose

Provides information about a particular display adapter's video mode.

## Fields

| Field | Type | Meaning |
| --- | --- | --- |
| Format | uint32 | Pixel format |
| Width | int | Pixel width |
| Height | int | Pixel height |
| RefreshRate | int | Number of times the display updates per second |
| Data | IntPtr | According to SDL documentation: "driver-specific data" |