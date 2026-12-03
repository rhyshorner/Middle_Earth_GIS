# Screenshot capture checklist

Use this checklist for the portfolio images and the [engineering case study](CASE_STUDY.md). The captures are pending.

## Setup

- [ ] Open `StartupScene` in the pinned Unity Editor and enter Play Mode using the [README walkthrough](../../README.md#run-the-terrain-demo-in-unity).
- [ ] Confirm the camera moves and both dataset colours appear before taking screenshots. Green identifies 1 m samples and red identifies 256 m samples.
- [ ] Use the committed procedural fixtures. Leave the terrain generators disabled during capture. Save images with the filenames below and record the commit, camera position, and view mode used for each.

## Captures

- [ ] **Representative Game view** · `terrain-game-view.png`

  Frame the terrain from an oblique angle with the contiguous fine region and the surrounding coarse terrain visible. Use the Game view without Editor panels.

  Suggested caption — “Unity fly-through of procedural terrain on a shared 256 m tile grid.”

- [ ] **Mixed-resolution terrain** · `terrain-mixed-resolution.png`

  Include a full green tile next to a red tile. Orient the camera so the difference in surface detail is apparent.

  Suggested caption — “Green tiles use 1 m elevation samples and red tiles use 256 m samples. Each tile covers 256 m × 256 m.”

- [ ] **Top-down wireframe** · `terrain-tile-wireframe.png`

  In Play Mode, use a top-down or wireframe Scene view and frame adjacent red and green tiles. If the finest grid is too dense to read, keep both tile outlines visible and include a closer crop.

  Suggested caption — “Adjacent terrain meshes share the same footprint and use different vertex densities.”

- [ ] **Camera-driven streaming** · `terrain-streaming-before.png`, `terrain-streaming-after.png`

  Show the live chunk manager hierarchy or Console beside the camera position. With Unity Z near 384 m, cross Unity X = 512 m eastward from cell `(1, 1)` to `(2, 1)`. The radius-12 window can then include coarse tile `(14, 1)`. Return west across the same boundary and confirm the tile unloads. Capture the two states with the relevant tile identifiable by name.

  Suggested caption after verification — “Crossing a 256 m grid boundary adds terrain tiles to the streaming window. Returning across the boundary unloads tiles that leave the window.”

- [ ] **Mixed-resolution seam, if visible** · `terrain-mixed-resolution-seam.png`

  Inspect the boundary between coarse tile `(2, 3)` and fine tile `(3, 3)`. Aim at Unity X = 768 m and Z = 896 m, near the shared edge midpoint. Use an oblique side view that shows both surfaces. If the discontinuity is hard to see, keep the numeric comparison in the case study and record the visual check separately.

  Suggested caption if reproduced — “At this mixed-resolution edge, the fine sample is 90 m and the coarse mesh edge interpolates to 110 m. The stored terrain and mesh geometry imply a 20 m difference at the midpoint.”
