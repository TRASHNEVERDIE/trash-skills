---
name: sprite-animation
description: Create expressive 2D sprite animation with timing, keyframes, and clean sprite sheet workflows.
---

# Sprite Animation

Sprite animation is timing plus drawing economy: strong key poses, held frames, and anticipation sell motion more than frame count. Plan actions, then draw only frames that change the read.

## When to use

- Animating characters for 2D games: idle, run, jump, attack, hurt.
- Building sprite sheets, atlases, and animation state machines.
- Fixing sliding feet, mushy timing, or inconsistent character volume.
- Exporting animations from Aseprite, Krita, or similar tools into an engine.

## Workflow

1. **Define the action list** — States and transitions the game needs, with frame counts and loop points for each.
   - Animate gameplay states, not decorative extras first.

2. **Block key poses** — Draw extremes first: anticipation, action, follow-through, settle; check silhouette readability at game size.
   - If keys do not read, in-betweens will not help.

3. **Set timing before detail** — Assign frame durations (holds on impacts, fast transitions) and preview at game speed.
   - 12 fps with good timing beats 24 fps evenly spaced.

4. **Keep volume and anchors** — Consistent character height, ground line, and pivot point across frames to avoid jitter.
   - Use onion skin and a fixed canvas per action.

5. **Match movement speed** — Run cycle stride length must match in-game move speed or feet slide; calculate pixels per cycle.
   - Test in engine, not only in the art tool.

6. **Add secondary motion** — Hair, cloth, weapon lag, and squash/stretch on landings sell weight cheaply.
   - Secondary motion follows the body, delayed by a frame or two.

7. **Export clean sheets** — Trim or grid consistently, power-of-two atlases where required, no bleeding between frames (padding).
   - Name files action_frame consistently for import.

8. **Wire states in engine** — Animation state machine driven by gameplay state (grounded, velocity, attacking) with interrupt rules.
   - Attacks and hurt must interrupt locomotion predictably.

## Quality checks

- [ ] Silhouettes read clearly at actual game resolution.
- [ ] Feet do not slide; pivots and ground line are stable.
- [ ] Timing has anticipation, impact holds, and follow-through.
- [ ] Sheets import without bleeding, jitter, or missing frames.
- [ ] State transitions never trap the character in wrong animations.

## Pitfalls

- **Even timing**: Uniform frame spacing feels floaty; hold keys, snap transitions.
- **Detail before poses**: Polished frames of a weak pose still read poorly.
- **Pivot drift**: Changing anchor points make characters wobble in engine.
- **Frame count worship**: More frames of mush lose to fewer, stronger keys.
- **Animating in isolation**: Cycles must be tested at game scale, speed, and background contrast.
