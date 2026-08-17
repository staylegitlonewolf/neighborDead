# NeighborDEAD-Core Contracts

This document defines engine-neutral gameplay contracts. It is not Roblox code and it is not PlayCanvas implementation code.

## Player health

```text
HealthState = { current, maximum, isDowned, isDead }
```

Damage is applied through one resolver. Death emits one transition and restart creates a clean new state.

## Weapon contract

```text
WeaponDefinition = {
  id, slot, magazineSize, reserveAmmo, fireMode,
  fireInterval, reloadDuration, damage, range
}
```

The weapon controller requests fire/reload. The combat authority validates ammo, timing, range, and target before applying damage.

## Infected state contract

```text
IDLE → DETECT → CHASE → ATTACK
  ↘ LOSE_TARGET / STAGGER / DEAD
```

Each infected owns its local state; survival mode owns spawning and scaling.

## Survival scaling

Difficulty tier increases every 30 seconds. Scaling values are configuration data and may affect enemy count, health, speed, spawn rate, or composition.

## UI data

HUD consumes read-only state: health, ammo, survival time, wave, difficulty, and defeated count. UI cannot directly mutate gameplay state.

## Engine notes

- Engine-neutral: contracts, names, transitions, and data shapes above.
- PlayCanvas-specific: entity hierarchy, script attributes, event wiring, scene loading, and navigation implementation.
- Roblox Lite conversion notes: translate only compatible contracts later; do not share engine-specific code or graphic content.
