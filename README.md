# apple-vision-pro-new

## Known markup issue before testing parallax

The checked-in `<title>` tag is not closed correctly. If the page renders blank, verify that the title is closed before debugging the `pointermove` handler in `index.js` or the scene styles.

**Source to inspect:** [`index.html`](index.html), [`main.css`](main.css), [`index.js`](index.js).
