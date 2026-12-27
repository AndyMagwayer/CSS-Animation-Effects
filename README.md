# CSS-Animation-Effects

Open [index.html](index.html) to inspect the browser exercise.

## Separate the caption from tile alignment

The `.container` in [main.css](main.css) is a flex row with a 40px gap. Its fifth direct child in [index.html](index.html) is a `p`, so the caption participates in the same centering calculations as the four square tiles. If the tiles must be centered as a group independently of the caption, nest the tiles in their own layout wrapper in a derivative. Confirm the group's center in the layout inspector before changing just the gap.
