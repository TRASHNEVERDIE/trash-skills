---
name: roblox-animation-priority-blending
description: Layer character animations with priorities, weights, and smooth fades.
---

# Roblox Animation Priority Blending

Layer character animations with priorities, weights, and smooth fades.

## When to use

Use this when emotes, tools, and movement animations fight each other on the same character.

- Holding a tool while walking, jumping, or emoting.
- Upper-body actions over locomotion.
- Hit reactions interrupting attacks cleanly.

## Workflow

1. Assign priorities deliberately: Core locomotion lowest, Action highest.
2. Play tracks through one animation controller module per character.
3. Fade tracks in and out with explicit times instead of hard stops.
4. Use weight adjustment for partial blends like aiming while running.
5. Stop action tracks on death, stun, or tool unequip.
6. Preload animation assets and reuse AnimationTrack objects.
7. Sync gameplay timing (hit frames) to animation markers, not guesses.
8. Test combinations: run plus aim, jump plus emote, stun mid-swing.

## Quality checks

- No T-posing or frozen limbs when tracks overlap.
- Transitions look smooth at normal game speed.
- Gameplay events fire on the intended animation frames.
- Unequipping tools leaves no stuck poses.

## Pitfalls

- Playing the same track twice stacks weight unexpectedly.
- Action priority emotes block locomotion until they end.
- Animation speed changes desync marker-based timing.
- Client-only animations need replication thought for other players.

## Server authority

Animations are presentation; the server validates the action the animation represents.
