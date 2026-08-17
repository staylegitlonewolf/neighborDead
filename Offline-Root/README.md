# NeighborDEAD PlayCanvas Offline Root

This folder is the offline source-organization scaffold for the NeighborDEAD PlayCanvas flagship.

It mirrors the approved runtime root hierarchy from the reference images. It is not a PlayCanvas Editor export and does not claim that runtime systems exist yet.

## Root rules

- `_BOOT` initializes first.
- `_SYSTEMS` owns cross-cutting managers and shared coordination.
- `_PLAYER` owns the player branch, camera rig, weapon mounts, health, and interaction hooks.
- `_WEAPONS`, `_INFECTED`, `_SURVIVAL`, and `_UI` remain modular content/system branches.
- `_LEVEL` contains playable scene content and test environments.
- `_DEV` contains developer-only fixtures and diagnostics.
- No gameplay behavior is attached directly to this offline root container.

See `../docs/OFFLINE-ROOT-HIERARCHY.md` for the branch contract and PlayCanvas mapping.
