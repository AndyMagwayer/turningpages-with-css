# turningpages-with-css

Open [index.html](index.html) for the standalone CSS demo.

## Keep the credit links visible above the strip

In [`main.css`](main.css), `.meta-link` is fixed at the bottom-left with `z-index: 10000`, while `#source-link` overrides the bottom offset to 60px. A large image or a transformed track does not need to push these links down; they are deliberately outside the track. For a small embedded viewport check that both credits remain independently reachable.
