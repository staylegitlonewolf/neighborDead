# Agent Instructions — NeighborDEAD PlayCanvas

## Identity

You are working on the NeighborDEAD PlayCanvas flagship, v0.0.1. The prototype target is the Grandview Hotel escalating infected survival mode.

## Hard boundaries

- Keep this project separate from NeighborDEAD Lite Roblox.
- Do not use Roblox APIs, Lua, R15 assumptions, Roblox-specific assets, or Roblox runtime code.
- Do not delete or replace working systems without inspecting references and explaining the reason.
- Keep mature graphic content out of the prototype; use tactical non-graphic feedback.
- Do not claim completion without exercising the system or clearly labeling Editor-only checks.

## Required workflow

`INSPECT → REPORT → PLAN → IMPLEMENT → VALIDATE → DOCUMENT`

Before editing, inspect the complete project structure, existing `README.md`, scripts, configuration, scenes, and assets. Keep changes modular and record them in `CHANGELOG.md`.

## Architecture ownership

- Core contracts: engine-neutral gameplay data and events.
- Player: movement, health, damage, death, respawn, interaction hooks.
- Camera: first-person and over-the-shoulder presentation.
- Weapons: loadout, fire, ammo, reload, damage request, feedback hooks.
- Infected: state machine, navigation, attack, damage, death.
- Survival: waves, scaling, timer, restart.
- UI: menu and HUD presentation only.

The game-state layer coordinates these systems; it must not become an oversized catch-all manager.

## Completion labels

Use `NOT STARTED`, `IN PROGRESS`, `IMPLEMENTED`, `TESTED`, `FAILED`, and `BLOCKED`. `COMPLETE` requires the v0.0.1 Definition of Done and evidence.
