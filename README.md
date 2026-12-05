# Middle_Earth_GIS

Middle_Earth_GIS is a Unity prototype that streams multi-resolution terrain as a fly camera moves across a shared 256 m tile grid. It uses procedural elevation data to demonstrate how a sparse, detailed dataset can supplement broad, coarse coverage.

The long-term vision is a digital Middle-earth GIS that represents terrain, settlements, roads, regions, history, and lore as interconnected, searchable geospatial data.

## Terrain demo

![Unity Game view with detailed green hills beside broad red terrain facets](Docs/Portfolio/Screenshots/terrain-mixed-resolution.png)

*The debug colours identify the elevation datasets. Green uses 1 m sample
spacing and red uses 256 m sample spacing. Both use 256 m square tiles.*

![Unity Scene view with tightly packed terrain triangles on the left and large, sparse triangles on the right](Docs/Portfolio/Screenshots/terrain-wireframe.png)

*The wireframe shows how the two sample spacings produce different mesh
densities on the shared grid.*

## Project status

- **Implemented terrain demo.** Camera-driven tile loading and unloading, priority-based dataset selection, and runtime generation of terrain meshes and colliders.
- **Experimental GIS core.** C# feature and dataset models, ID registries, basic validation, and in-memory point queries by bounding box or distance. These APIs are separate from the fly-through.
- **Roadmap.** Interactive map layers, a persistent world database, a world editor, atlas generation, and community-contributed datasets. See the [development roadmap](Docs/GIS/DevelopmentRoadmap.md).

## Technology stack

The project uses C# and [Unity 6.4, version 6000.4.9f1](UnityProject/Fantasy_World_GIS/ProjectSettings/ProjectVersion.txt). Terrain renders with Universal Render Pipeline (URP) 17.4.0. The project declares Input System 1.19.0 and Unity Test Framework 1.6.0. The fly camera uses Unity's legacy keyboard and mouse input API. Terrain metadata uses JSON, and height samples use raw binary UInt16 files. See the [package manifest](UnityProject/Fantasy_World_GIS/Packages/manifest.json).

## Run the terrain demo in Unity

1. In Unity Hub, add the clone's nested `UnityProject/Fantasy_World_GIS` folder.
   It contains `Assets`, `Packages`, and `ProjectSettings`. Open it with Unity
   `6000.4.9f1`.
2. Wait for Unity to finish resolving packages and importing assets. Check
   the Console for compilation errors before continuing.
3. In Unity's Project window, double-click `Assets/Scenes/StartupScene.unity`.
   Confirm **StartupScene** is open in the Hierarchy, then press **Play**.
   `SampleScene` is a Unity template scene and does not contain the terrain demo.

The synthetic terrain fixtures are committed under `Assets/Data/Terrain`. No
terrain generation is required.

The fly camera uses Unity's legacy Input API. The project already has **Active
Input Handling** set to **Both** in **Edit > Project Settings > Player**.

| Control | Action |
| --- | --- |
| Mouse | Look |
| W, A, S, D | Fly forward, left, backward, and right |
| Space / Left Ctrl | Ascend / descend |
| Left Shift | Fly faster |
| R | Reset the camera position |

A fresh GitHub checkout successfully launched the terrain demo in
`StartupScene` with Unity `6000.4.9f1`. Follow the portfolio
[fresh-clone verification checklist](Docs/Portfolio/SCREENSHOT_CHECKLIST.md#fresh-clone-verification).

## Terrain architecture

Each tile covers 256 m × 256 m. The two datasets use the same coordinates and tile footprint with different sample densities.

| Dataset | Sample spacing | Samples per tile | Tiles | Priority |
| --- | ---: | ---: | ---: | ---: |
| Fine | 1 m | 257 × 257 | 10 | 100 |
| Coarse | 256 m | 2 × 2 | 400 | 1 |

At startup the dataset registry discovers manifests and indexes tile coordinates. When the camera crosses a grid boundary, the streamer updates the desired tile set. For a new tile, the resolver chooses the highest-priority dataset whose coverage bounds and tile index match. The coarse dataset supplies tiles where fine data is absent, when coarse coverage is available.

```mermaid
flowchart TD
    Files["Terrain manifests and tile filenames"] --> Registry["Discovery and tile index"]
    Camera["Fly camera position"] --> Stream["Terrain streaming"]
    Stream -->|Load or unload tiles| Manager["Chunk manager"]
    Registry --> Resolver["Dataset resolver"]
    Manager -->|Resolve requested tile| Resolver
    Resolver -->|Return selected dataset| Manager
    Manager --> Loader["Load JSON and binary heights"]
    Loader -->|Return tile data| Manager
    Manager --> Renderer["Create terrain object"]
    Renderer --> Mesh["Generate mesh from samples"]
    Mesh -->|Return mesh| Renderer
    Renderer --> Output["Assign mesh, collider, and material"]
```

See the [architecture overview](Docs/Architecture/Overview.md), [coordinate system](Docs/GIS/CoordinateSystem.md), [terrain data format](Docs/GIS/TerrainRepresentation.md), and [project vision](Docs/GIS/Master_Context.md).

The [engineering case study](Docs/Portfolio/CASE_STUDY.md) examines the terrain design and a measured mixed-resolution seam.

## Known limitations

- Mixed-resolution tile edges have no seam stitching. The committed samples show a 20 m edge-height mismatch at one fine/coarse boundary.
- Tile file reads, mesh generation, and collider setup run synchronously. Runtime performance has yet to be measured.
- The committed player build list enables `SampleScene`. A standalone terrain demo needs `StartupScene` and a way to package the raw height files and JSON metadata.

## License and asset provenance

See the [MIT License](LICENSE) for the project software and associated documentation. The terrain fixtures are procedural and carry source information in their manifests. The Unity project includes URP template assets. Unity materials and Tolkien-related intellectual property are subject to their applicable terms and rights.
