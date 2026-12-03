# Development roadmap

## Purpose

This roadmap summarises the [detailed development plan](../Middle_Earth_GIS_Development_Plan.md). Phase numbers follow that plan. The milestones and exit criteria below describe planned outcomes.

## Current status

**Phase 2 — Terrain Technology is the current technical milestone.** The repository contains a terrain-streaming prototype that selects between two procedural datasets on a shared tile grid. The experimental GIS core already provides in-memory feature models and point queries. Terrain import, editing, and export remain planned. Standalone launch still needs player data packaging and verification. See the [architecture overview](../Architecture/Overview.md) for the implemented scope.

The professional portfolio documentation work is separate from the technical milestones.

---

# Phase -1 — Project Setup

## Goal

Create the repository, documentation structure, development environment, and Unity implementation.

### Deliverables

- Git repository
- Documentation structure
- Unity project
- Development standards
- Source control integration

### Exit Criteria

- Repository operational
- Documentation established
- Unity project builds successfully
- Development workflow documented

---

# Phase 0 — Foundation Architecture

## Goal

Establish the core architectural foundations.

### Deliverables

- CoordinateSystem.md
- ChunkSystem.md
- [Terrain data system](TerrainDataSystem.md)
- Terrain loading
- Terrain saving
- Chunk streaming

### Exit Criteria

- Terrain datasets load successfully
- Terrain datasets save successfully
- Chunk streaming operational
- Core architecture documented

---

# Phase 1 — GIS Core

## Goal

Create the engine-independent GIS foundation.

### Deliverables

- GISFeatureArchitecture.md
- DatasetArchitecture.md
- Registry architecture
- Query framework
- Validation framework
- Serialization framework

### Exit Criteria

- Datasets can be loaded
- Features can be queried
- Validation operational
- GIS core independent of Unity

---

# Phase 2 — Terrain Technology

## Goal

Build a complete terrain workflow.

### Deliverables

- Terrain import pipeline
- Terrain editing tools
- Terrain persistence
- Terrain export pipeline
- Multi-resolution terrain support
- Dataset generation pipeline

### Exit Criteria

- Terrain can be imported
- Terrain can be edited
- Terrain persists correctly
- Terrain exports successfully
- Resolution hierarchy operational

### Terrain Resolution Hierarchy

```text
256m
128m
64m
32m
16m
8m
4m
2m
1m
```

### Planned terrain authority

```text
Highest Resolution Available
=
Authoritative Truth
```

The current prototype checks datasets in manifest priority order. The two supplied manifests give the finer dataset the higher priority.

---

# Phase 3 — World Database

## Goal

Represent Middle-earth as structured GIS datasets.

### Deliverables

- Terrain datasets
- Road datasets
- River datasets
- Settlement datasets
- Region datasets
- Structure datasets
- Vegetation datasets

### Exit Criteria

- Middle-earth represented as GIS data
- Dataset validation operational
- GIS interoperability verified

---

# Phase 4 — World Editor

## Goal

Create tools for editing world datasets.

### Deliverables

- Terrain editor
- Road editor
- River editor
- Settlement editor
- Region editor
- Validation tools

### Exit Criteria

- World data editable through tools
- Validation integrated into editing workflows

---

# Phase 5 — Atlas Generation

## Goal

Generate maps directly from GIS datasets.

### Deliverables

- Political maps
- Topographic maps
- Road maps
- River maps
- Settlement maps
- Atlas generation framework
- Export pipeline

### Exit Criteria

- Complete atlases generated automatically
- Atlas generation independent of Unity

### Core Principle

```text
GIS Data
    ↓
Atlas Generation
    ↓
Maps
```

---

# Phase 6 — Vertical Worlds

## Goal

Support multiple overlapping world layers.

### Deliverables

- Layer architecture
- Interior support
- Portal system
- Underground world support

### Exit Criteria

- Multiple layers supported
- Layer transitions operational
- Moria-style worlds supported

### Core Principle

```text
Coordinate
+
Layer
=
Location
```

---

# Phase 7 — Community Edition

## Goal

Transform the project into a community platform.

### Deliverables

- Contribution standards
- Validation pipeline
- Documentation portal
- Dataset packaging
- Community world support

### Exit Criteria

- New contributors can participate successfully
- Community-created worlds supported

---

# Phase 8 — Runtime World

## Goal

Generate a real-time explorable world from datasets.

### Deliverables

- Runtime terrain streaming
- Dataset streaming
- Runtime world generation
- Navigation systems
- Vertical world integration

### Exit Criteria

- Large worlds stream successfully
- Runtime generated entirely from datasets

---

# Phase 9 — Living World

## Goal

Build optional simulation systems.

### Deliverables

- Time system
- NPC framework
- Economy framework
- Event system
- Historical records

### Exit Criteria

- Dynamic simulations operational
- Historical state preserved

---

# Phase 10 — Beyond Middle-earth

## Goal

Transform the platform into a general-purpose world GIS system.

### Deliverables

- Multi-world support
- Engine independence
- Plugin architecture
- SDK
- Data pack system

### Exit Criteria

- Platform functions without Middle-earth
- New worlds can be created without code changes
