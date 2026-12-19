---
name: character-walk-cycle-animation
description: Animate a convincing walk cycle with contact, passing, and weight shifts in 2D or 3D.
---

# Character Walk Cycle Animation

A walk cycle is controlled falling: contacts, down, passing, up. Get weight and timing right and
personality can be layered on top.

## When to use

- Character animation for film/games
- Sprite and skeletal game cycles
- Mascot and explainer characters
- Animation tests and portfolios

## Workflow

1. Set cycle length by style: 24 frames relaxed (on twos), 12 brisk, at 24fps reference.
2. Pose contacts first: heel strike front, toe-off back, arms opposite to legs.
3. Add down pose after contact (body lowest, knee bent absorbing weight).
4. Passing pose: standing leg straight, swinging leg passes, body highest.
5. Up pose before next contact; head and hips bob twice per cycle.
6. Hips rotate and sway; shoulders counter-rotate for life.
7. Arms swing from shoulder with elbow lag; hands follow through.
8. Feet: heel strike, flat, toe-off roll; no sliding during contact if moving.
9. Check silhouette and spacing chart; even spacing looks robotic.
10. Loop test for 4+ cycles; adjust timing for character weight/personality.

## Quality checks

- Weight reads: down/up bob clear
- Feet plant without sliding
- Counter-rotation hips vs shoulders
- Loop seamless over many cycles
- Silhouette distinct at contacts
- Personality visible in timing/posture

## Pitfalls

- Legs moving but body height constant: floating
- Arms swinging same side as legs
- Feet sliding during contact phase
- Even spacing, metronome feel
- No hip sway: stiff mannequin walk
- Cycle length wrong for character size
