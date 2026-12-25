# turningpages-with-css

Open [index.html](index.html) for the standalone CSS demo.

## Distinguish the static track from a working drag gallery

[index.html](index.html) stores initial `data-mouse-down-at` and `data-prev-percentage` attributes on the track, but contains no JavaScript to read or update them. In [main.css](main.css) the track starts at `left: 50%` and has a fixed `translate(0%, -50%)`, with page overflow hidden. Dragging is not implemented in this revision. Add a controller or native scroll surface before presenting the offscreen photos as reachable.
