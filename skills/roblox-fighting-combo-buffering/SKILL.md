---
name: roblox-fighting-combo-buffering
description: Make fighting-game combos feel responsive with input buffering and cancel windows.
---

# Roblox Fighting Combo Buffering

Make fighting-game combos feel responsive with input buffering and cancel windows.

## When to use

Use buffering when light-heavy-special chains must register inputs pressed slightly early.

- Three-hit strings with branching enders.
- Special cancels from specific combo hits.
- Air juggles with gravity scaling.

## Workflow

1. Define combo strings as data: input, animation, damage, cancel window.
2. Buffer inputs for about 0.15 seconds before the current move can cancel.
3. Validate combo state on the server: range, facing, target state.
4. Scale damage and hitstun down as combo length grows.
5. Give defenders escape options: burst, block, or wakeup timing.
6. Sync hit effects to animation markers for impact feel.
7. Show combo counter and damage total in the HUD.
8. Playtest on high ping; buffering should hide latency, not create drops.

## Quality checks

- Inputs pressed slightly early still chain correctly.
- Infinite combos are impossible by damage or hitstun scaling.
- Defenders have a real escape decision.
- Combo state resets cleanly on whiff or block.

## Pitfalls

- Client-authoritative hits let modified clients hit from anywhere.
- Buffer windows too long cause accidental moves.
- Hitstun without scaling enables touch-of-death strings.
- Animation length and cancel data must stay in sync when retuned.

## Server authority

The server confirms each combo hit's range and state before applying damage.
