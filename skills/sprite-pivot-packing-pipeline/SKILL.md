---
name: sprite-pivot-packing-pipeline
description: Build a sprite pipeline with consistent pivots, trimming, atlas packing, and naming for 2D games.
---

# Sprite Pivot and Packing Pipeline

Build a sprite pipeline with consistent pivots, trimming, atlas packing, and naming for 2D games.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Characters jitter because pivots differ per frame.
- Atlases waste memory or bleed colors between sprites.
- Artists export sprites with inconsistent sizes and names.

## Inputs to gather

- Sprite sizes, animation frame counts
- Engine atlas tools: Unity Sprite Atlas, Godot, TexturePacker
- Target texture memory budget

## Workflow

1. **Define pivot rules.** Feet-center for characters, center for projectiles; document per category.
2. **Keep canvas consistent.** Same canvas size per animation set so frames align without manual offsets.
3. **Trim with care.** Auto-trim transparent borders but preserve pivot offset metadata.
4. **Pack atlases by usage.** UI, characters, and level sprites in separate atlases loaded when needed.
5. **Pad against bleeding.** 2-4px padding and extrude edges to stop color fringing at mips.
6. **Name systematically.** character_action_frame numbering that sorts correctly.
7. **Automate export.** Script from art tool to atlas to engine import settings; no manual steps.

## Quality checks

- [ ] Animations play without positional jitter.
- [ ] No color bleeding at any zoom or mip level.
- [ ] Atlas memory per scene is known and budgeted.
- [ ] New sprites enter the game via the script, not by hand.

## Pitfalls

- Pivots set per frame by eye.
- One giant atlas forcing all sprites into memory always.
- Lossy compression artifacts on crisp pixel art.
- Renaming sprites after animations reference them.

**Deliverable:** A documented sprite pipeline with pivot rules and automated packing.
