# Vision-style interface prototype

Open [index.html](index.html) after correcting the known unclosed title in a local test copy.

## Anchor the sidebar highlight to its intended panel

The `.selector` inside `.sidebar` uses absolute positioning (`top` and `left`: `0.25rem`), but the sidebar is not positioned in [main.css](main.css). Meanwhile `.ui` receives a transform from [index.js](index.js), which can establish a containing block for absolute descendants. When extending the sidebar, use a positioned sidebar as the highlight's containing block and compare its alignment before and after pointer movement. The highlight is a visual element, not a selection handler.
