# changing-shapes-maga

Browser prototype. Source: [index.html](index.html), [main.css](main.css), [index.js](index.js).

## The responsive rules scale the same fixed geometry

[main.css](main.css) scales the control at widths of 800 px and 400 px rather than rebuilding the layout. If widening the switch or using longer captions, test near both breakpoints: scaling can shrink the text, while its original fixed layout still affects where the group fits.
