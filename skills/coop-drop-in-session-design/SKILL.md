---
name: coop-drop-in-session-design
description: Design drop-in/drop-out co-op for your own game: session flow, scaling, loot, and disconnect handling.
---

# Co-op Drop-In Session Design

Design drop-in/drop-out co-op for your own game: session flow, scaling, loot, and disconnect handling.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Friends joining mid-session breaks quests or spawns.
- Solo balance collapses with extra players.
- Disconnects lose progress or duplicate loot.

## Inputs to gather

- Player count and roles
- Shared vs. personal loot and progression
- Host migration expectations

## Workflow

1. **Define session states.** Lobby, in-mission, results; joining allowed in which states with what catch-up.
2. **Scale encounters, not just health.** More enemies and mechanics per player before inflating HP bars.
3. **Personalize loot.** Each player gets own drops; trading rules decided explicitly.
4. **Sync progression fairly.** Guest progress saves to their profile; host world state rules documented.
5. **Handle disconnects.** Rejoin window, AI takeover or safe despawn, no progress loss for others.
6. **Design revive and wipe rules.** Downed state, revive time, and team-wipe consequences create co-op tension.
7. **Test worst networks.** Latency, packet loss, and host quit mid-boss.

## Quality checks

- [ ] Joining mid-mission spawns safely with current objectives.
- [ ] Difficulty scales without bullet-sponge enemies.
- [ ] A disconnect never corrupts saves or duplicates items.
- [ ] Solo play remains fully viable.

## Pitfalls

- Shared loot causing arguments the design could prevent.
- Guests unable to keep anything they earned.
- Scaling only enemy health by player count.
- No plan for host leaving.

**Deliverable:** A session flow spec with scaling, loot, and disconnect rules.
