# changing-shapes-maga

Browser prototype. Source: [index.html](index.html), [main.css](main.css), [index.js](index.js).

## Reusing the switch twice

The event listener is attached to `#toggle-button`, not the document, but it looks up its checkbox and both captions by global ID. Copying the block with the same IDs does not create two independent switches. To reuse the visual design, scope the queries to each wrapper and preserve a unique checkbox ID for each label’s `for` attribute.
