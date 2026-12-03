# Streaming Multi-Resolution Terrain in Unity

## Engineering problem

A fantasy GIS needs broad terrain coverage and the option to add local detail. The prototype tests how to load both from the same world grid as an observer moves through it. The key constraints were a stable tile address, sparse fine coverage, and terrain data that could be consumed independently of the Unity scene. Middle-earth supplies the project context, while the terrain fixtures are procedural.

## Architecture and implementation

**Use one tile footprint.** The world uses a local grid in metres with a south-west origin. A tile key identifies a 256 m × 256 m area at either resolution. One fine tile has 257 × 257 samples at 1 m spacing, including both endpoints on each axis. One coarse tile has 2 × 2 samples at 256 m spacing. Unity maps the horizontal GIS axes to X and Z, leaving Y for height. [Coordinate model](../GIS/CoordinateSystem.md) · [Terrain representation](../GIS/TerrainRepresentation.md)

**Use priority and availability to resolve overlapping datasets.** The registry scans manifests and builds an in-memory index from tile filenames at startup. The resolver checks coverage bounds and tile presence in descending manifest priority. The fine dataset takes precedence for its available tiles. The coarse dataset can supply the same tile address where fine data is absent. The camera uses the same grid for both. [Dataset registry](../../UnityProject/Fantasy_World_GIS/Assets/Scripts/Terrain/TerrainDatasetRegistry.cs) · [Dataset resolver](../../UnityProject/Fantasy_World_GIS/Assets/Scripts/Terrain/TerrainDatasetResolver.cs)

**Keep streaming, loading, and rendering separate.** On a camera grid-cell change, the streamer compares the desired and loaded tile sets. For each new tile, the manager resolves a dataset and loads its metadata and binary samples. The renderer turns the samples into a mesh with a collider, applies a debug material colour, and places the object using the tile bounds. File I/O, mesh construction, and collider setup are synchronous in the prototype. [Streaming component](../../UnityProject/Fantasy_World_GIS/Assets/Scripts/Terrain/TerrainStreamingSystem.cs) · [Chunk manager](../../UnityProject/Fantasy_World_GIS/Assets/Scripts/Terrain/TerrainChunkManager.cs) · [Chunk renderer](../../UnityProject/Fantasy_World_GIS/Assets/Scripts/Terrain/TerrainChunkRenderer.cs)

## Engineering challenge

A shared footprint keeps tile edges aligned in plan view. Elevations can still differ where a coarse mesh edge spans many fine samples. The audit compared the east edge of coarse tile `(2, 3)` with the west edge of fine tile `(3, 3)`, both at GIS X = 768 m.

| Position on shared edge | GIS Y | Coarse edge | Fine sample |
| --- | ---: | ---: | ---: |
| South endpoint | 768 m | 96 m | 96 m |
| Midpoint | 896 m | 110 m, linearly interpolated | 90 m |
| North endpoint | 1,024 m | 124 m | 124 m |

The 20 m midpoint difference follows from the committed height samples and the mesh generator's straight edge between adjacent vertices. The files used were [coarse height samples](../../UnityProject/Fantasy_World_GIS/Assets/Data/Terrain/MiddleEarth_256m_Test/terrain_P002_P003.bin) and [fine height samples](../../UnityProject/Fantasy_World_GIS/Assets/Data/Terrain/MiddleEarth_1m_Test/terrain_P003_P003.bin). The [mesh generator](../../UnityProject/Fantasy_World_GIS/Assets/Scripts/Terrain/TerrainMeshGenerator.cs) builds each tile independently and has no stitching step.

## Evidence and open verification

**Verified from source and data.** The committed scene connects the fly camera to the terrain streaming components. The repository contains 400 coarse tiles and ten fine tiles. All 410 metadata files reference binary files with the expected sample counts. A full fine tile has 66,049 vertices and 131,072 triangles under the current mesh algorithm. Those figures describe data and mesh sizes.

**Pending in Unity.** The audit did not run the Unity scene. Visual confirmation of tile transitions and the seam, a fresh-checkout Editor run, and standalone launch remain unverified. No frame-time or tile-load measurements were collected. The [screenshot checklist](SCREENSHOT_CHECKLIST.md) records the views and steps for gathering that evidence.
