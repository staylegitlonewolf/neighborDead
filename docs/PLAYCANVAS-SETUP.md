# PlayCanvas Editor Setup — v0.0.1

## Current limitation

The planning workspace does not currently contain a PlayCanvas project or Editor scene. These steps are the required setup contract for the actual project.

## Project structure

Create or open the actual project, then organize assets and scripts under:

```text
Assets/
├── Scripts/Core
├── Scripts/Player
├── Scripts/Camera
├── Scripts/Combat
├── Scripts/Infected
├── Scripts/Survival
├── Scripts/UI
├── Scenes
├── Models
├── Materials
├── Audio
└── Config
```

## Required entities

Create `GrandviewHotel_Prototype` with:

- `Runtime` — runtime-created entities and reset boundary.
- `PlayerSpawn` — player start point.
- `InfectedSpawnZones` — tagged spawn volumes or points.
- `Navigation` — walkable blockout and navigation configuration.
- `MainCamera` — camera entity owned by the camera system.
- `DirectionalLight` and optional atmosphere entities.
- `SurvivalSystems` — entity holding survival and state scripts.

## Script attachment contract

Attach only one owner for each responsibility. Document every script attribute and event in the actual project README after the project exists. Keep tuning values in configuration or PlayCanvas script attributes.

## Editor verification

Verify the scene in the PlayCanvas Editor, then run the local preview. If the Editor is unavailable, record the work as structurally validated rather than runtime tested.
