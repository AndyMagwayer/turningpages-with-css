# turningpages-with-css

## Why landscape pictures are cropped

The track's thumbnails in [main.css](main.css) occupy a portrait box of `40vmin × 56vmin` and use `object-fit: cover`. A landscape image fills the slot by cropping its sides. Check the subject's position when replacing artwork; reserve `contain` for cases where a fully visible image matters more than edge-to-edge coverage.
