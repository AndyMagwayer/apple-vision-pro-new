# apple-vision-pro-new

## Tune pointer response separately from rendering

[index.js](index.js) takes input from `pointermove`, then uses `requestAnimationFrame` and the `easing()` helper for drawing. To diagnose lag after the document is rendering, inspect pointer coordinates and frame easing separately. Keep the checked-in markup limitation in mind: the title tag must be closed before the interface can run.
