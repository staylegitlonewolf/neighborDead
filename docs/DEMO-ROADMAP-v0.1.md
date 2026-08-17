# NeighborDEAD Demo v0.1 — PlayCanvas Roadmap

Status: LOCKED DEMO SCOPE / RUNTIME NOT YET IMPLEMENTED

## Demo goal

Build a focused solo-first demo that proves player controls, camera, weapons, interaction, objectives, smart infected, encounter spawning, difficulty profiles, restart flow, and performance before networking or PvP.

## Demo content

### Campaign_01_Precinct

- Movement, weapon, interaction, and objective tutorial
- Restore power
- First infected ambush
- Reach extraction

### Campaign_02_Subway

- Multiple entry routes
- Checkpoint and door systems
- Larger infected encounters
- Horde finale and escape

### Horde_01_FoundationPlaza

- Solo playable first
- Designed for future 1–4-player co-op
- Five demo waves
- Elite-infected finale followed by extraction

## Difficulty profiles

Use one AI system with data-driven profiles:

| Setting | Normal | Insane |
|---|---:|---:|
| Infected health | 1.0x | 1.1x |
| Infected damage | 1.0x | 1.4x |
| Perception range | 1.0x | 1.3x |
| Simultaneous attackers | 2 | 4 |
| Campaign infected cap | 8 | 12 |
| Reaction time | 0.65 sec | 0.25 sec |
| Pickup availability | 1.0x | 0.75x |
| Flanking frequency | Low | High |

Insane should make infected more aware, coordinated, and aggressive—not simply much harder to kill.

## Encounter system

The first implementation target is a `_DEV` encounter sandbox containing one player, one infected template, two entrance triggers, two spawn groups, and a Normal/Insane selector.

Suggested PlayCanvas entity structure:

```text
DEV_EncounterSandbox
├── PlayerSpawn
├── InfectedTemplate
├── Encounter_Street_01
│   ├── Trigger_FromNorth
│   ├── Trigger_FromSouth
│   ├── SpawnGroup_East
│   │   ├── SpawnPoint_01
│   │   ├── SpawnPoint_02
│   │   └── SpawnPoint_03
│   └── SpawnGroup_West
│       ├── SpawnPoint_04
│       └── SpawnPoint_05
└── DifficultySelector
```

`encounterTrigger` attributes should include:

- `encounterId`
- `spawnGroups`
- `minimumInfected`
- `maximumInfected`
- `spawnDelay`
- `activateOnce`
- `cooldown`
- `requiredObjective`
- `completionEvent`
- `difficultyMultiplier`

The director must reject spawn points that are too close, visible to the camera, occupied, or unreachable by navigation.

## Shared systems

Campaign and Horde reuse:

- `infectedManager.js`
- `infectedSpawnPoint.js`
- `encounterTrigger.js`
- `missionDirector.js`
- `waveDirector.js`
- `difficultyScaler.js`
- `objectiveTrigger.js`

## Recommended build order

1. `_DEV` encounter sandbox and debug visualization.
2. One original NeighborRig player and one infected template.
3. First-person / over-the-shoulder camera and weapon loop.
4. Two entrance triggers and validated spawn groups.
5. Normal/Insane profile switching.
6. Transfer the tested encounter into `Campaign_01_Precinct`.
7. Build `Campaign_02_Subway`.
8. Build `Horde_01_FoundationPlaza` and five-wave finale.
9. Add optional co-op compatibility after solo stability.

## Explicit exclusions

- No PvP in the demo.
- No networking requirement for v0.1.
- No progression, clans, store, or live-service systems.
- No full campaign production scope.

## Art references

The referenced files were found and remain external references until the actual PlayCanvas project is available:

- `C:\Users\Lonewolf\Desktop\NeighbotDEAD - Game Photos\game-logo.png`
- `C:\Users\Lonewolf\Desktop\NeighbotDEAD - Game Photos\background-p1.png`
