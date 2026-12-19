---
name: roblox-animation
description: Plan, create, and integrate character animations for Roblox games.
---

# Roblox Animation

Use this skill when creating character animation for your own Roblox game:
idles, walks, attacks, emotes, tool holds, and NPC motion. It covers the
workflow from idea to in-game playback that feels responsive.

## When To Use

- Adding custom movement, combat, or interaction animations.
- Fixing stiff, sliding, or mistimed character motion.
- Building emotes or victory poses players can trigger.
- Animating NPCs, pets, or creatures with custom rigs.

## Animation Principles

- Anticipation: a small wind-up before the main action.
- Follow-through: hair, tools, and limbs settle after the action.
- Timing: fast actions feel powerful; slow actions feel heavy.
- Silhouette: the pose should read from gameplay camera distance.
- Weight: feet plant, hips shift, and the body commits to movement.

Even simple blocky rigs feel alive when timing and poses are clear.

## Workflow

1. Define purpose, duration, loop behavior, and priority.
2. Record or imagine reference: how a person would really move.
3. Block key poses first: start, extreme, and end.
4. Add in-betweens only where motion needs guidance.
5. Polish arcs, easing, and secondary motion.
6. Export, publish to your account or group, and test in game.
7. Tune speed and blending with actual gameplay, not only in editor.

## Rig Considerations

- Know whether you target R6, R15, or a custom rig, and stay consistent.
- Check joint names and Motor6D structure before animating.
- Custom rigs need an AnimationController or Humanoid to play tracks.
- Keep root motion in mind; most Roblox animation is in-place.
- Test with different avatar scales and body types if supported.

## Priorities And Blending

Animation priority decides what overrides what:

- Idle: lowest, the default resting state.
- Movement: walks and runs above idle.
- Action: attacks, interactions, and tool use.
- Action2 to Action4: stronger overrides for special states.
- Core: reserved for essential states like death or sitting.

Set fade times deliberately. Short fades feel snappy for combat;
longer fades feel smooth for emotes and idle transitions.

## Playing Animations In Code

Preload tracks, reuse them, and stop them cleanly:

```lua
local animator = humanoid:WaitForChild("Animator") :: Animator
local track = animator:LoadAnimation(animation)
track.Priority = Enum.AnimationPriority.Action
track:Play(0.1)
track.Stopped:Once(function()
    -- return control to movement state
end)
```

- Cache loaded tracks per character instead of reloading every use.
- Use animation events or markers for hit frames and sound cues.
- Speed up or slow down with `AdjustSpeed` for combos and effects.
- Never let animation timing alone decide server damage.

## Combat And Tools

- Align the visual hit frame with the server hit check window.
- Give attacks readable wind-up so opponents can react.
- Recovery frames create risk; skipping them makes spam dominant.
- Tool grip poses should keep the handle believable in the hand.
- Test animations while moving, jumping, and turning.

## NPC And Creature Motion

- Idle variation prevents statues: breathing, looking, shifting weight.
- Patrol walks need foot speed matched to movement speed.
- Alert and chase states should change posture, not only speed.
- Death and despawn animations should clear the scene quickly.

## Emotes

- Keep emotes loopable or cleanly ending back at idle.
- Make them cancelable by movement unless intentionally locked.
- Preview emotes from front, side, and typical third-person angles.
- Respectful, fun poses age better than edgy ones.

## Quality Checks

- No foot sliding at the intended movement speed.
- Poses read clearly from behind and from the side.
- Transitions have no pops, snaps, or one-frame T-poses.
- Animation works after respawn and on other players' screens.
- Priority conflicts tested: attack while running, emote while sitting.
- File size and count reasonable for loading on mobile.

## Common Pitfalls

- Animating every joint every frame, creating noisy motion.
- Forgetting to set looped on idles and walks.
- Using the wrong priority so attacks never show over movement.
- Publishing animations under the wrong owner for the game.
- Beautiful editor motion that is too slow for gameplay response.
- Ignoring how accessories and layered clothing clip during poses.

## Iteration Tips

- Watch playback at half speed to spot sliding and arc problems.
- Compare against reference video frame by frame for key poses.
- Change timing before adding more keyframes; timing fixes most issues.
- Get a second pair of eyes; animators go blind to their own loops.
