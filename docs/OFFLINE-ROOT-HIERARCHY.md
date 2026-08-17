# NeighborDEAD PlayCanvas Offline Root Hierarchy

Status: `IMPLEMENTED` as an offline folder scaffold only

Date: 2026-08-17

## Purpose

`Offline-Root/` mirrors the approved PlayCanvas runtime organization shown in the hierarchy references. It gives the project a stable local ownership map before the actual PlayCanvas project is exported or created.

This is not runtime evidence. No PlayCanvas scene, entity, script asset, template, or executable gameplay system has been created by this scaffold.

## Root tree

```text
Offline-Root/
├── _BOOT/
├── _SCENES/
├── _SYSTEMS/
├── _PLAYER/
│   └── PlayerRoot/
│       ├── CharacterModel/
│       ├── CharacterController/
│       ├── CameraRig/
│       │   ├── FirstPersonCamera/
│       │   └── ShoulderCamera/
│       ├── WeaponMount/
│       │   ├── PrimarySlot/
│       │   └── SecondarySlot/
│       ├── InteractionOrigin/
│       └── AudioEmitter/
├── _WEAPONS/
├── _INFECTED/
├── _SURVIVAL/
├── _UI/
│   └── Screen2D/
│       ├── HUD/
│       ├── Menus/
│       └── Prompts/
├── _LEVEL/
│   ├── _DEV_EncounterSandbox/
│   ├── Prototype_GrandviewHotel/
│   ├── Campaign_01_Precinct/
│   ├── Campaign_02_Subway/
│   └── Horde_01_FoundationPlaza/
├── _AUDIO/
└── _DEV/
```

## Scene boundary

`_SCENES` stores loading/manifests. `_LEVEL` stores level content. This keeps scene orchestration separate from authored geometry and encounter data.

`_DEV_EncounterSandbox` is the first build target. `Prototype_GrandviewHotel` is an internal integration proving ground, not a fourth demo map. The locked v0.1 shipping set remains:

1. `Campaign_01_Precinct`
2. `Campaign_02_Subway`
3. `Horde_01_FoundationPlaza`

## Runtime mapping later

When the real PlayCanvas project exists, this offline tree should map to PlayCanvas Assets, Templates, Scripts, Scenes, and Entities deliberately. Do not bulk-import the folder as if it were an engine project.

| Offline branch | Later PlayCanvas responsibility |
|---|---|
| `_BOOT` | bootstrap scene/entity and shared startup scripts |
| `_SYSTEMS` | managers and engine-neutral contracts |
| `_PLAYER` | player entity branch, camera rig, weapon mounts |
| `_WEAPONS` | weapon templates, scripts, and data |
| `_INFECTED` | infected template, AI, spawn groups |
| `_SURVIVAL` | waves, timer, difficulty, restart |
| `_UI` | Screen2D and world-space prompt presentation |
| `_LEVEL` | scenes, level entities, triggers, spawn markers |
| `_AUDIO` | licensed audio assets and routing metadata |
| `_DEV` | diagnostics and editor/test-only fixtures |

## Rules

- Keep the runtime root an organizational container; attach behavior to named child entities.
- Systems publish events/contracts instead of directly searching unrelated content branches.
- UI displays state; it does not own player, weapon, infected, or survival authority.
- Keep Roblox/Lua/R15 content out of this PlayCanvas tree.
- Keep mature graphic content out of the prototype.
- Do not label a branch `TESTED` until the actual PlayCanvas runtime is exercised.
