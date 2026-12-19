---
name: wave-function-collapse-tiles
description: Generate tile maps with wave function collapse using adjacency rules and constraint propagation.
---

# Wave Function Collapse Tiles

WFC turns hand-authored tile rules into endless coherent maps. Rule quality and contradiction handling decide success.

## When to use

- Procedural maps need local coherence, like roads meeting roads
- Hand-placing tiles for every level is too slow
- Generated maps have broken connections or dead ends

## Workflow

1. **Author tiles with sockets**
   Each tile edge declares what it connects to: road, wall, water, door; symmetry reduces rule count.

2. **Weight tiles by frequency**
   Common floor tiles outweigh rare landmarks so maps feel natural, not like a showcase.

3. **Propagate constraints**
   Choosing a tile collapses neighbors' options; always pick the lowest-entropy cell next.

4. **Handle contradictions**
   Backtrack or restart with a new seed; cap retries and fall back to a hand-made template.

5. **Post-process for playability**
   Flood-fill to verify connectivity, carve paths between key points, place spawn and exit last.

6. **Seed and log generation**
   Store the seed with the level so bugs and great maps are reproducible.

## Quality checks

- Generated maps pass connectivity checks every time
- Roads, rivers, and walls connect without orphan edges
- Generation finishes within loading budget
- Same seed reproduces the same map

## Pitfalls

- Rules so loose maps look like noise
- Rules so tight generation constantly contradicts itself
- No connectivity pass, leaving unreachable areas
- Tile weights making rare tiles appear everywhere
