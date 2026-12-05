# Streaming Multi-Resolution Terrain in Unity

## Engineering problem

A fantasy GIS needs broad terrain coverage and the option to add local detail. The prototype tests how to load both from the same world grid as an observer moves through it. The key constraints were a stable tile address, sparse fine coverage, and terrain data that could be consumed independently of the Unity scene. Middle-earth supplies the project context, while the terrain fixtures are procedural.

![Elevated Unity Game view showing two small areas of detailed terrain within a broad field of coarse tiles](Screenshots/terrain-overview.png)

*The overview shows sparse fine coverage (green) within the broader coarse
dataset (red).*

## Architecture and implementation

**Use one tile footprint.** The world uses a local grid in metres with a south-west origin. A tile key identifies a 256 m × 256 m area at either resolution. One fine tile has 257 × 257 samples at 1 m spacing, including both endpoints on each axis. One coarse tile has 2 × 2 samples at 256 m spacing. Unity maps the horizontal GIS axes to X and Z, leaving Y for height. [Coordinate model](../GIS/CoordinateSystem.md) · [Terrain representation](../GIS/TerrainRepresentation.md)

![Scene view wireframe with a dense patch of small triangles beside coarse terrain made of large triangles](Screenshots/terrain-wireframe.png)

*The fine mesh fills the left foreground with small triangles. The coarse mesh
to the right uses large triangles over the same tile footprint.*

**Use priority and availability to resolve overlapping datasets.** The registry scans manifests and builds an in-memory index from tile filenames at startup. The resolver checks coverage bounds and tile presence in descending manifest priority. The fine dataset takes precedence for its available tiles. The coarse dataset can supply the same tile address where fine data is absent. The camera uses the same grid for both. [Dataset registry](../../UnityProject/Fantasy_World_GIS/Assets/Scripts/Terrain/TerrainDatasetRegistry.cs) · [Dataset resolver](../../UnityProject/Fantasy_World_GIS/Assets/Scripts/Terrain/TerrainDatasetResolver.cs)

**Keep streaming, loading, and rendering separate.** On a camera grid-cell change, the streamer compares the desired and loaded tile sets. For each new tile, the manager resolves a dataset and loads its metadata and binary samples. The renderer turns the samples into a mesh with a collider, applies a debug material colour, and places the object using the tile bounds. File I/O, mesh construction, and collider setup are synchronous in the prototype. [Streaming component](../../UnityProject/Fantasy_World_GIS/Assets/Scripts/Terrain/TerrainStreamingSystem.cs) · [Chunk manager](../../UnityProject/Fantasy_World_GIS/Assets/Scripts/Terrain/TerrainChunkManager.cs) · [Chunk renderer](../../UnityProject/Fantasy_World_GIS/Assets/Scripts/Terrain/TerrainChunkRenderer.cs)

![Unity Editor showing coarse chunk objects in the Hierarchy, both terrain layers in Game view, and dataset lookup messages in the Console](Screenshots/terrain-mixed-resolution-editor.png)

*The Editor capture shows generated coarse chunk objects alongside both
rendered datasets. The Console shows tile lookups that resolved to no dataset.*

## Engineering challenge

A shared footprint keeps tile edges aligned in plan view. Elevations can still
differ where a coarse mesh edge spans many fine samples.

![Oblique view of open gaps where the edges of the green fine terrain meet the red coarse terrain](Screenshots/terrain-boundary-seam.png)

*The capture shows visible gaps along a mixed-resolution boundary.*

The audit measured a shared edge from the stored height samples and mesh
geometry. It compared the east edge of coarse tile `(2, 3)` with the west edge
of fine tile `(3, 3)`, both at GIS X = 768 m. The table gives the elevations for
that tile pair independently of the screenshot.

| Position on shared edge | GIS Y | Coarse edge | Fine sample |
| --- | ---: | ---: | ---: |
| South endpoint | 768 m | 96 m | 96 m |
| Midpoint | 896 m | 110 m, linearly interpolated | 90 m |
| North endpoint | 1,024 m | 124 m | 124 m |

The 20 m midpoint difference follows from the committed height samples and the mesh generator's straight edge between adjacent vertices. The files used were [coarse height samples](../../UnityProject/Fantasy_World_GIS/Assets/Data/Terrain/MiddleEarth_256m_Test/terrain_P002_P003.bin) and [fine height samples](../../UnityProject/Fantasy_World_GIS/Assets/Data/Terrain/MiddleEarth_1m_Test/terrain_P003_P003.bin). The [mesh generator](../../UnityProject/Fantasy_World_GIS/Assets/Scripts/Terrain/TerrainMeshGenerator.cs) builds each tile independently and has no stitching step.

## Evidence and open verification

**Verified from source and data.** The committed scene connects the fly camera
to the terrain streaming components. The repository contains 400 coarse tiles
and ten fine tiles. All 410 metadata files reference binary files with the
expected sample counts. The mesh algorithm produces 66,049 vertices and
131,072 triangles per fine tile, and four vertices and two triangles per
coarse tile.

**Confirmed Editor launch.** The terrain demo launched from a fresh GitHub
checkout using `StartupScene` in Unity `6000.4.9f1`. The captures document
rendered terrain, mesh density, and a visible boundary gap.

**Open verification.** Camera controls, camera-driven tile loading and
unloading, and standalone launch remain unverified. Frame time and tile-load
latency have yet to be measured. [Screenshot and verification checklist](SCREENSHOT_CHECKLIST.md)
