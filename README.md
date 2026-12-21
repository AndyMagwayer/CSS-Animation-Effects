# CSS-Animation-Effects

## Keep the stripes continuous at the loop boundary

[main.css](main.css) repeats the background on a 40px tile and animates its position from 40px to 0px. Those endpoints differ by one tile. If changing the pattern size, recheck the displacement so the animation can still wrap without a visible seam.
