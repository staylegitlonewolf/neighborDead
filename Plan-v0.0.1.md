# NeighborDead — PlayCanvas Roadmap

Version: v0.0.1  
Project type: PlayCanvas flagship game  
Engine: PlayCanvas  
Language: JavaScript  
Status: Baseline established; runtime project not yet present

## Project boundary

NeighborDEAD PlayCanvas is the flagship version of NeighborDEAD. It is completely separate from NeighborDEAD Lite, which is the Roblox-safe adaptation. Do not modify, merge, or overwrite the Roblox project from this workspace.

The initial prototype target is the Grandview Hotel and an escalating infected survival mode. The PlayCanvas player rig is custom and R15-independent.

## v0.0.1 goal

Establish a clean, reusable PlayCanvas foundation for a playable Grandview Hotel survival prototype.

The first vertical slice is intentionally small: move, aim, fire one test weapon, fight infected, survive escalating waves, die, restart, and return to the menu.

## Locked PlayCanvas v0.0.1 boundaries

- Do not use Roblox APIs, Lua, R15 assumptions, Roblox assets, or Roblox-specific runtime architecture.
- Do not add graphic gore solely for the prototype; use readable tactical feedback.
- Preserve existing files and assets until their references are understood.
- Do not claim PlayCanvas runtime completion while the actual project/editor scene is unavailable.

## Workstreams

### 1. Project foundation

- [ ] Confirm the local project structure and development entry point.
- [ ] Add a clear README with install, run, and build instructions.
- [ ] Keep source, public assets, documentation, and release output separated.
- [ ] Define the supported PlayCanvas/runtime version.

### 2. Editor and scene workflow

- [ ] Provide a local project hub or start page.
- [ ] Create/open a project from the local machine.
- [ ] Create a basic scene with camera, lighting, and placeholder geometry.
- [ ] Add hierarchy, selection, transform editing, duplicate, and delete workflows.
- [ ] Add play/test mode with a reliable reset path.

### 3. NeighborDead gameplay foundation

- [ ] Define the player controller boundary.
- [ ] Add a graybox test area for movement and interaction experiments.
- [ ] Document the first gameplay loop before implementing content-heavy systems.
- [ ] Keep campaign, story, weapons, AI, and map content modular.

### 4. Assets and content

- [ ] Create an asset naming and folder convention.
- [ ] Separate temporary test assets from approved game assets.
- [ ] Track placeholders that need final art, audio, animation, or VFX.
- [ ] Do not copy Roblox-only systems into this project.

### 5. Documentation and releases

- [ ] Maintain design decisions in `docs/decisions/`.
- [ ] Maintain feature notes and checklists in `docs/roadmap/`.
- [ ] Add local/offline help for the team where practical.
- [ ] Define a repeatable Windows build and test process.
- [ ] Record each milestone and known limitation.

## Suggested project organization

```text
NeighborDEAD -Playcanvas -Plan v0.0.1/
├── plan-v0.0.1.md
├── README.md
├── docs/
│   ├── decisions/
│   └── roadmap/
├── src/
├── public/
├── tests/
└── releases/
```

Create these folders as implementation begins; do not add placeholder code just to fill them.

## Definition of done for v0.0.1

- [ ] Team can launch the project locally from documented instructions.
- [ ] A basic scene opens and renders reliably.
- [ ] A player/test object can be moved in the graybox area.
- [ ] The scene can be saved and reopened without losing core data.
- [ ] The project boundary from NeighborDead Lite is documented.
- [ ] The next milestone has an ordered task list and identified risks.

## Not in v0.0.1

No final campaign, giant production maps, complete weapon library, clans, Roblox systems, or polished cinematic content. Those can be planned after the foundation is stable.

## Next action

Inventory the existing PlayCanvas project files, choose the first runnable scene, and convert the highest-value foundation item into a small testable task.
