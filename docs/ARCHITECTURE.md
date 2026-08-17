# NeighborDEAD PlayCanvas v0.0.1 Architecture

## Runtime boundary

The PlayCanvas project should contain engine-facing scripts that depend on PlayCanvas APIs and engine-neutral contracts that do not. Roblox code must not be imported.

## Module boundaries

```text
GameState
├── MainMenu
├── SurvivalMode
├── RestartFlow
└── SceneLifecycle

Player
├── PlayerController
├── HealthComponent
├── InteractionController
└── AnimationHooks

Camera
├── FirstPersonCamera
├── OverShoulderCamera
└── CameraCollision

Combat
├── LoadoutController
├── WeaponController
├── AmmoState
├── DamageResolver
└── CombatFeedback

Infected
├── InfectedController
├── InfectedStateMachine
├── NavigationAdapter
└── InfectedSpawner

UI
├── MainMenuView
├── SurvivalHud
└── SettingsView
```

## Ownership rules

- UI reads state and sends intent; it does not own health, ammo, damage, or wave progression.
- Weapon configuration is data-driven.
- Survival mode owns wave timing and scaling.
- Infected controllers own individual state, not global match flow.
- Scene entities expose tags, attributes, and script references documented in the setup guide.

## First prototype scene

`GrandviewHotel_Prototype` should contain a player spawn, navigable blockout, infected spawn zones, camera space, lighting hooks, and a restart-safe runtime root.

## Infected simulation budget

The infected architecture must support layered simulation: full hero agents near active players, simplified mid-distance agents, lightweight far swarms, and a specialized swarm-pile controller for vertical access. The budget and promotion/demotion rules belong in configuration so the prototype can scale without replacing the AI architecture.
