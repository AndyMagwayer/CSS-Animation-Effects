# CSS-Animation-Effects

Open [index.html](index.html) to inspect this browser exercise.

## Use both background layers to change stripe transparency

The two 45° and 135° gradients in [main.css](main.css) use `#00f376` and `#00f37666`, respectively; the latter has an alpha channel of 40%. When changing the overlapping stripe effect, inspect the layers separately in DevTools by temporarily disabling one gradient. A single global opacity change would fade both layers and the whole box rather than only the translucent diagonal.
