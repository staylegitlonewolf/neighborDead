# NeighborDEAD PlayCanvas — v0.0.1

NeighborDEAD PlayCanvas is the flagship PlayCanvas edition. It is separate from NeighborDEAD Lite, the Roblox-safe adaptation.

## Current baseline

This folder currently contains the planning baseline only. The actual PlayCanvas project, scene, package configuration, and JavaScript runtime have not yet been supplied or created.

The approved first prototype is:

`Main Menu → New Game → Grandview Hotel → escalating infected survival → death/restart`

## Before implementation

1. Open or provide the actual PlayCanvas project.
2. Follow [AGENTS.md](AGENTS.md) and [docs/PLAYCANVAS-SETUP.md](docs/PLAYCANVAS-SETUP.md).
3. Preserve existing assets and scripts until their references are audited.
4. Use [docs/V0.0.1-TEST-CHECKLIST.md](docs/V0.0.1-TEST-CHECKLIST.md) to record evidence.

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [PlayCanvas setup](docs/PLAYCANVAS-SETUP.md)
- [NeighborDEAD-Core contracts](docs/NEIGHBORDEAD-CORE.md)
- [v0.0.1 test checklist](docs/V0.0.1-TEST-CHECKLIST.md)
- [Roadmap](Plan-v0.0.1.md)
- [Offline root hierarchy](docs/OFFLINE-ROOT-HIERARCHY.md)
- [v0.0.2 Runtime Foundation](docs/roadmap/v0.0.2-runtime-foundation.md)

## Repository boundary

This repository is for the NeighborDEAD PlayCanvas flagship. NeighborDEAD Lite Roblox and the shared Meshy Asset Factory remain separate projects. Meshy-approved exports may be imported later through an explicit review and project manifest; Meshy credentials and staging data never belong here.

## Platform boundary

Do not copy Roblox scripts or Roblox-specific assets into this project. Only engine-neutral gameplay contracts may be translated between editions.
