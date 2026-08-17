# NeighborDEAD PlayCanvas — Current Phase

Version: v0.0.1  
Phase: Core Architecture & Survival Prototype  
Status: BASELINE ESTABLISHED / PLAYCANVAS RUNTIME PROJECT NOT PRESENT

## Product identity

This is the NeighborDEAD flagship game built with PlayCanvas and JavaScript. It is separate from NeighborDEAD Lite Roblox. The first prototype target is a custom-rig, Grandview Hotel escalating infected survival mode.

## Source documents

- [Roadmap](Plan-v0.0.1.md)
- [PlayCanvas storyboard](../Our%20Team/Playcanvas-StoryBoard.md)
- [Locked decisions](../Our%20Team/DECISION-LOG.md)
- [Shared workflow](../Our%20Team/AGENT-WORKFLOW.md)
- [Architecture](docs/ARCHITECTURE.md)
- [PlayCanvas setup](docs/PLAYCANVAS-SETUP.md)
- [NeighborDEAD-Core](docs/NEIGHBORDEAD-CORE.md)
- [v0.0.1 test checklist](docs/V0.0.1-TEST-CHECKLIST.md)
- [Flagship gameplay language and smart infected decision](docs/decisions/0002-flagship-gameplay-language.md)
- [Demo v0.1 roadmap](docs/DEMO-ROADMAP-v0.1.md)
- [Demo scope and encounter director decision](docs/decisions/0003-demo-scope-and-encounter-director.md)

## Current status

The planning baseline is established. Inspection found no PlayCanvas project, scene, package manifest, or runtime entry point is available yet. Documentation and architecture contracts are created, but PlayCanvas Editor/runtime implementation is not claimed.

The offline ownership scaffold is now present under [`Offline-Root`](Offline-Root/README.md). It mirrors the approved runtime root hierarchy and separates the developer encounter sandbox, Grandview integration proving ground, and the three locked demo maps. This is organization evidence only; it does not change the runtime status.

## First approved direction

The approved first direction is Grandview Hotel escalating infected survival: move, toggle camera, fire one test weapon, fight infected, survive waves that increase every 30 seconds, die, restart, and return to the menu.

The longer demo scope is now staged as two campaign levels (`Campaign_01_Precinct`, `Campaign_02_Subway`) and one solo-first Horde map (`Horde_01_FoundationPlaza`) with Normal and Insane profiles. The first implementation target is a `_DEV` encounter sandbox; PvP and networking remain deferred.

The flagship target now also includes objective-driven vertical hotel survival, layered smart-infected simulation, barricade and alternate-route pressure, searchable supplies, quiet-to-chaos pacing, and a clean tactical HUD. These are locked design direction, not completed runtime features.

The ordered next milestone is [`v0.0.2 Runtime Foundation`](docs/roadmap/v0.0.2-runtime-foundation.md). The actual PlayCanvas project must be created or exported before runtime implementation begins.
