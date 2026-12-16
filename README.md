# turningpages-with-css

Browser prototype. Source: [index.html](index.html), [main.css](main.css).

## Track markers are not controls

`#image-track` declares `data-mouse-down-at` and `data-prev-percentage` in HTML. Those attributes are only values; they cannot move the image strip by themselves. When adapting this layout, define the input mechanism explicitly before describing the track as draggable. For a static variant, make sure the cropped items remain reachable.
