# CSS-Animation-Effects

Open [index.html](index.html) alongside its stylesheet to inspect the demo.

## Check the visible author label as a link

In [index.html](index.html), the anchor inside the `p` is closed before the text `Magamed`, so the displayed word is not inside that link. [main.css](main.css) applies pointer cursor and a color change to `p:hover`, which can misleadingly suggest that the word is clickable. Test the accessible link name and click the visible text; move the name inside the anchor if it is intended to navigate.
