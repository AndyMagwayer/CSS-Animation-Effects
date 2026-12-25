# CSS-Animation-Effects

Open [index.html](index.html) to inspect this browser exercise.

## Keep the visual tiles in a still preview

The tile background moves in a one-second infinite animation from [main.css](main.css); the hue and orientation are assigned separately through `--i`. For a motion-sensitive variant, use `prefers-reduced-motion` to stop the background animation while retaining each tile's color and orientation. The static composition remains meaningful without continuous stripes, so disabling the whole container is unnecessary.
