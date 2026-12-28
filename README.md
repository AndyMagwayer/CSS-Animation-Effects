# CSS-Animation-Effects

Open [index.html](index.html) to inspect the browser exercise.

## Keep the repeated pattern square in its own coordinate system

[main.css](main.css) uses `background-size: 40px 40px` on every tile and rotates each tile as a whole. A rectangular pattern size, such as 40px by 20px, changes the local stripe geometry before rotation; the 90° and 270° tiles then display that stretched pattern in a different orientation from their neighbors. Inspect both orientations before accepting a new aspect ratio for the texture; this is independent of the overall tile size.
