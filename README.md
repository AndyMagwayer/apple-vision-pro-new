# Vision-style interface prototype

## Pointer geometry after resizing

In [index.js](index.js), `rect` and `iconsRect` are captured once at startup with `getBoundingClientRect()`. The `pointermove` callback later calculates coordinates from those saved rectangles and the current viewport dimensions. If the scene shifts after resizing or rotating a device, verify the coordinate origin before changing the animation speed.

| Suggested check | What to compare |
| --- | --- |
| Move to the center at first load | Pointer and scene origin |
| Resize the window and move again | Pointer alignment with the new bounds |
| Reload at the smaller size | Whether the issue disappears with fresh rectangles |

Recalculate geometry when the layout changes if testing confirms stale bounds. These are source-derived checks, not verified browser results.
