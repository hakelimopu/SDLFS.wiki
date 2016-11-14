# Init.System (class)

## Purpose

Initialize SDL subsystems

## Constructor

`System (flags)`

| Parameter | Type | Purpose |
| --- | --- | --- |
| flags | [Init.Init](Init_Init) | Subsystems to initialize|

## Methods

| Method | Purpose |
| --- | --- |
| [initSubSystem](Init_System_initSubSystem) | Initialize a subsystem |
| [quitSubSystem](Init_System_quitSubSystem) | Quit a subsystem |
| [wasInit](Init_System_wasInit) | Determine the initialized status of a subsystem |

## Usage

```
//initialize video and events
use system = new Init.System(Init.Init.Video ||| Init.Init.Events)
```