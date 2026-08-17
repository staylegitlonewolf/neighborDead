# Decision 0002 — Flagship Gameplay Language and Smart Infected

Status: Locked design direction  
Applies to: NeighborDEAD PlayCanvas flagship only

## Gameplay language

NeighborDEAD PlayCanvas combines:

- Tight, weighty over-the-shoulder combat inspired by the general feel of classic cinematic survival shooters.
- Optional first-person aiming and player-controlled camera switching.
- Detailed vertical indoor spaces with corridors, rooms, stairways, barricades, balconies, and alternate routes.
- Minimal tactical HUD and context-sensitive interactions.
- Objective-driven survival, quiet exploration, and sudden escalation.

This is a design-language reference only. Do not copy copyrighted assets, code, names, maps, or distinctive protected presentation.

## Grandview Hotel structure

The first flagship prototype may grow around:

- Reception and barricaded entrance
- Hotel corridors and searchable guest rooms
- Maintenance passages
- Kitchen and restaurant
- Stairwells and elevators
- Security office and supply containers
- Upper-floor balconies
- Atrium swarm-pile test area
- Rooftop extraction area
- Multiple breach entrances

## Smart infected behavior

Infected should be able to hear gunshots, alarms, footsteps, breaking glass, and radio noise; investigate last-known positions; search rooms; use alternate routes; attack doors and barricades; crawl through openings; climb suitable geometry; surround isolated players; coordinate through temporary leaders or shared group movement; reposition when appropriate; pressure multiple entrances; form swarm piles; and remember dangerous locations for a limited time.

## Layered simulation

Do not give every infected a full expensive brain. Use simulation tiers:

| Layer | Responsibility |
|---|---|
| Nearby hero infected | Full perception, navigation, combat, searching, climbing, and reactions |
| Mid-distance infected | Simplified navigation and group steering |
| Far swarm | Lightweight crowd movement and animation |
| Swarm pile | Specialized climbing and elevation system |

The system must expose configurable budgets so the number of full-AI agents can be tuned for desktop performance.

## HUD territories

- Objective: upper-left
- Squad status: right side
- Weapon and ammunition: lower-right
- Interaction prompt: near the object
- Reticle: center
- Threat indicators: temporary and contextual

## Camera contract

- Exploration uses a wider over-the-shoulder view.
- Aiming tightens the camera behind the selected shoulder.
- First-person remains an optional player-controlled mode.
- Camera collision protection and configurable offsets are required.

This decision informs future implementation and does not claim any runtime system is complete.
