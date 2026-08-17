# Decision 0003 — NeighborDEAD Demo Scope and Encounter Director

Status: Locked design direction  
Applies to: NeighborDEAD PlayCanvas flagship demo

The first demo is solo-first and contains two campaign levels plus one Horde map. It uses one modular infected system with Normal and Insane data profiles. PvP and networking are deferred until the local gameplay loop is stable.

The encounter director is data-driven. Designers place trigger volumes, spawn groups, and spawn points in the scene. Entering a trigger activates an encounter from the appropriate direction without hard-coded world coordinates.

The director must validate distance, visibility, occupancy, navigation reachability, cooldown, and active-enemy budgets before spawning. Debug mode should visualize trigger bounds, spawn points, rejected points, active encounters, and current difficulty.

The recommended first proof is a small `_DEV` sandbox. Only after that passes should the system move into campaign and Horde scenes.
