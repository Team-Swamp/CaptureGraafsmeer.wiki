# Overview

The Route Highlighter is a simple system that draws a line between all the points in a list. The lines will indicate the route that you need to walk, and will update accordingly.

Written by: William

# Usage

## Flowchart

```mermaid
graph TD;
    Start --> DrawLines;
    DrawLines --> WalkToWaypoint;
    WalkToWaypoint --> RemovePreviousLine;
    RemovePreviousLine --> |if LastWaypoint | Done
    RemovePreviousLine --> |if not LastWaypoint | RedrawLines 
```

## Visual

- GIF moet nog worden toegevoegt.
  

# Settings

| Methods | Return | Description |
| --- | --- | --- |
| `-UpdateLine()` | `void` | This function will create the line between all of the designated points in the list |
| `-RemoveLine()` | `void` | This function will remove the previous line and reupdate all the current lines. This also takes care of disabling the lines when you've finished the route |