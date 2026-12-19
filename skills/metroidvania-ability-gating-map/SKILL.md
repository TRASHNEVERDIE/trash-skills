---
name: metroidvania-ability-gating-map
description: Design metroidvania maps where new abilities reopen old areas with shortcuts and secrets.
---

# Metroidvania Ability Gating Map

The genre lives on the moment a locked door becomes a shortcut. Map structure must make backtracking feel like discovery, not chores.

## When to use

- World map needs ability gates and interconnected loops
- Backtracking feels tedious in playtests
- Secrets and optional upgrades need fair hiding places

## Workflow

1. **Draw the map as a graph**
   Nodes are rooms, edges are connections; mark gates by required ability and check every area is reachable in order.

2. **Gate with verbs, not keys**
   Double jump, dash, and grapple change movement everywhere, unlike one-use keys that only open one door.

3. **Tease before you grant**
   Show the unreachable ledge or cracked wall early so gaining the ability triggers memory, not confusion.

4. **Build loops and shortcuts**
   Each new area should open a fast route back to a hub or save room, shortening future trips.

5. **Place secrets off the critical path**
   Optional health and ammo upgrades reward detours; required items never hide behind obscure secrets.

6. **Playtest the return trip**
   Time backtracking with new abilities; if it exceeds a few minutes without new content, add a shortcut.

## Quality checks

- Every gate is visible before its ability is earned
- Map graph has no unreachable or sequence-breaking dead ends
- Return trips reveal new routes or pickups
- Save rooms sit before bosses and after long climbs

## Pitfalls

- Gates that are just colored doors with matching colored keys
- Huge empty corridors connecting interesting rooms
- Fast travel so generous the interconnected map stops mattering
- Secrets requiring pixel-perfect jumps in a game about exploration
