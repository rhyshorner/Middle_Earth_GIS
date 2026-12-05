# Screenshot capture checklist

All five portfolio captures are complete. See the
[engineering case study](CASE_STUDY.md) for their interpretation.

## Fresh-clone verification

- [x] Launch the terrain demo from a fresh GitHub checkout in `StartupScene`
  using Unity `6000.4.9f1`.
  [README walkthrough](../../README.md#run-the-terrain-demo-in-unity)
- [ ] Record the checkout SHA and confirm the Console reports 10 fine chunks
  and 400 coarse chunks registered, with both datasets loading tiles.
- [ ] Verify the documented fly-camera controls in Game view, including `R` to
  reset the camera position.
- [ ] Test tile loading and unloading across a grid boundary. With Unity Z near
  384 m, cross X = 512 m eastward from cell `(1, 1)` to `(2, 1)` and confirm
  coarse tile `(14, 1)` loads. Cross back west and confirm it unloads.

## Captures

- [x] Elevated Game view showing the distribution of fine terrain within the
  coarse grid. [Terrain overview](Screenshots/terrain-overview.png)
- [x] Oblique Game view showing detailed fine terrain beside coarse facets.
  [Mixed-resolution terrain](Screenshots/terrain-mixed-resolution.png)
- [x] Scene view showing the difference in triangle density.
  [Terrain wireframe](Screenshots/terrain-wireframe.png)
- [x] Editor view showing chunk objects, both rendered layers, and Console
  messages. [Unity Editor evidence](Screenshots/terrain-mixed-resolution-editor.png)
- [x] Close-up showing visible gaps along the mixed-resolution boundary.
  [Boundary seam](Screenshots/terrain-boundary-seam.png)
