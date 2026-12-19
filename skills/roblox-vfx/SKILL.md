---
name: roblox-vfx
description: Create readable, performant particles, beams, trails, and impact effects.
---

# Roblox VFX

Use this skill when adding visual effects to your own Roblox game:
particles, beams, trails, highlights, screen feedback, and impact moments.
Good VFX communicate gameplay first and decorate second.

## When To Use

- Ability casts, hits, pickups, level-ups, and environmental ambience.
- Trails for movement, projectiles, or weapons.
- Beams for lasers, ropes, lightning, or connections.
- Feedback for damage, healing, blocking, and critical hits.

## Core Principles

- Readability beats realism. Players must parse effects at a glance.
- Every effect has a beginning, a peak, and a clean end.
- Color-code meaning consistently: danger, healing, reward, neutral.
- Keep the silhouette clear against bright and dark maps.
- Budget effects like money; mobile devices set the real limit.

## Workflow

1. Write the gameplay message: what happened, where, and how strong.
2. Block out timing with simple shapes before adding particles.
3. Layer in order: flash, main body, particles, light, sound, camera.
4. Tune size and lifetime at real gameplay camera distance.
5. Test in a busy scene with several players triggering it at once.
6. Profile particle counts and cut anything players cannot notice.

## Particles

- Use `ParticleEmitter` with a small set of reusable textures.
- Set rate, lifetime, speed, spread, and size curves deliberately.
- Use `Size` and `Transparency` sequences for soft fades in and out.
- Emit bursts with `Emit(count)` for impacts instead of constant rates.
- Parent emitters to attachments so effects follow moving parts cleanly.
- Disable `LightEmission` excess; additive stacking blows out quickly.

Typical impact burst:

```lua
local emitter = attachment:FindFirstChildOfClass("ParticleEmitter")
if emitter then
    emitter:Emit(18)
end
```

## Beams

- Beams need two attachments; plan anchor points on both objects.
- Use width curves to taper beams toward the target.
- Animate texture offset for energy or flow effects.
- Add a faint wider beam behind a bright core for glow without bloom.
- For lightning, jitter midpoint attachments briefly, then remove them.

## Trails

- Trails suit swords, projectiles, dashes, and vehicle motion.
- Keep lifetime short so trails show direction, not history.
- Fade transparency along the trail to avoid hard cutoffs.
- Match trail color to team or ability color language.

## Lights And Highlights

- Point lights are expensive in groups; use few, with short ranges.
- Flash a light for impacts, then tween it out quickly.
- Use `Highlight` for selection, objectives, and through-wall hints.
- Keep highlight fill subtle so models remain readable.

## Screen And Camera Feedback

- Small camera shake sells heavy hits; keep it brief and optional.
- Use vignette or edge flashes sparingly for damage direction.
- Hit-stop, a tiny time or animation pause, adds weight to melee.
- Always offer a setting to reduce shake and flashing.

## Client Versus Server

- Spawn purely cosmetic effects on clients for responsiveness.
- Server tells clients what happened; clients render the effect.
- Replicate only the trigger data: position, type, intensity, color.
- Never let effect timing decide gameplay outcomes like damage.

## Performance Budget

- Cap simultaneous emitters and particles per effect tier.
- Pool reusable effect rigs instead of cloning constantly.
- Scale down or skip minor effects on low graphics quality.
- Avoid transparent overlapping planes filling the whole screen.
- Test on a low-end phone profile, not only a desktop GPU.

## Quality Checks

- Effect reads correctly at normal camera distance and angle.
- Start and end are clean, with no popping textures.
- Ten simultaneous triggers stay smooth and not blinding.
- Colors match the game's meaning system everywhere.
- Effect still communicates with sound muted.
- Reduced-effects setting noticeably lowers intensity.

## Common Pitfalls

- Giant additive particles that hide gameplay and tank frame rate.
- Effects that linger so long players cannot tell what is active.
- Copying a style that clashes with the game's art direction.
- Forgetting to clean up temporary attachments and beams.
- Using server-spawned effects for everything, causing visible delay.
- No distinction between friendly and enemy versions of an effect.

## Iteration Tip

Record short clips of effects in context, compare side by side, and
change one variable at a time: size, timing, color, or particle count.
