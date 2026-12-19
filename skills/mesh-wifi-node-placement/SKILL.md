---
name: mesh-wifi-node-placement
description: Place mesh nodes for strong backhaul and even coverage instead of chasing dead spots to the edge.
---

# Mesh Wi-Fi Node Placement

A mesh node can only repeat what it receives. Placement halfway to the dead zone usually beats placement inside it.

## When to use

- One room has weak signal despite a mesh system
- Nodes show poor backhaul or frequent roaming drops
- Coverage is strong near the main router only
- You are adding a node to a multi-floor home

## Workflow

1. **Map the house.**
   Sketch floors, walls, doors and where people actually sit with devices; mark current dead spots.
2. **Anchor the main node.**
   Place it centrally and high, away from metal cabinets, aquariums and the floor.
3. **Place satellites halfway.**
   Put each node where signal from its parent is still strong, roughly midway to the weak area.
4. **Stagger floors.**
   Offset nodes between floors rather than stacking them vertically through concrete slabs.
5. **Check backhaul quality.**
   Use the app's link rating; relocate any node rated poor before adding more hardware.
6. **Prefer wired backhaul.**
   If ethernet exists, wire nodes and confirm the app reports wired backhaul.
7. **Walk-test roaming.**
   Carry a call through rooms and note where it drops or clings to a distant node.
8. **Tune transmit power.**
   Lower power in small homes so clients roam sooner instead of hanging on weakly.

## Quality checks

- [ ] Every node reports good or excellent backhaul
- [ ] Walk test keeps a call alive across rooms
- [ ] Nodes are elevated and not hidden in cabinets
- [ ] Dead spot tested with real apps, not just signal bars

## Pitfalls

- Putting the satellite inside the dead zone it should fix
- Adding nodes until interference makes things worse
- Hiding nodes behind TVs and metal doors
- Stacking nodes directly above each other through concrete
