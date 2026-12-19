---
name: blender-animation
description: Animate objects and simple characters in Blender with keyframes, basic rigs, and clean exports.
---

# Blender Animation

Animation is posing with timing. Start with one clear action, block the main poses
first, then smooth the movement. A short loop that reads well beats a long scene full of
wobble, especially on a modest laptop.

## When to use

- A prop, logo, or character needs to move in a render or game.
- You want a walk, bounce, spin, or opening-door loop.
- A static model feels dead in a short video or thumbnail scene.
- You are preparing an animated FBX or glTF for a game engine.
- You need camera movement that feels planned, not shaky by accident.

## Setup and inputs

- Blender with the timeline and graph editor areas visible.
- A model with origin at a sensible pivot, scale applied.
- Reference: a short phone video of the real motion, if possible.
- Decide frame rate first: 24 fps for film feel, 30 for games/video.
- Save versions like `bounce_v01.blend` before big changes.

## Workflow

1. **Set the stage.** Set frame range and fps in Output properties, and place the object at its start pose on frame 1.
2. **Block key poses.** Insert keyframes (I key) only at the extreme poses: start, highest, lowest, end. Ignore smoothness for now.
3. **Check timing.** Play it back. Hold poses a few frames where the eye needs to read them; move keys closer for snappier action.
4. **Use a simple rig.** For characters, add an armature with bones for hips, spine, head, arms, and legs; parent mesh with automatic weights, then fix stray weights in Weight Paint.
5. **Pose with IK where it helps.** Inverse kinematics on legs and arms keeps feet and hands planted; forward kinematics suits swinging arms and tails.
6. **Refine in the graph editor.** Switch interpolation to Bezier for smooth motion, ease in and out of holds, and delete keys that add noise.
7. **Add secondary motion.** Hair, cloth, antennae, or a backpack lag slightly behind the body. Offset their keys by 2-4 frames.
8. **Animate the camera last.** Keyframe camera only after the subject works, with slow moves and no sudden direction changes.
9. **Export cleanly.** Bake the action, name it clearly (idle, walk, jump), and export FBX or glTF with only the needed objects selected.

## Worked example

A bouncing ball: key it high, squash it flat on contact for 2 frames, stretch it as it
leaves, then settle. That one exercise teaches timing, squash, and easing better than a
week of random character posing.

## Quality checks

- [ ] The action reads clearly with sound off and at half speed.
- [ ] Feet or contact points do not slide during planted moments.
- [ ] Loops return to the first pose without a visible pop.
- [ ] No bone bends backwards or collapses the mesh badly.
- [ ] Exported file re-imports with the action name and length intact.
- [ ] File plays smoothly on the target device, not just your PC.

## Pitfalls

- Keyframing every frame from the start, which makes edits painful.
- Forgetting to apply scale, so bones and exports behave strangely.
- Moving the whole character instead of the hips bone, breaking loops.
- Too many keys in the graph editor causing jitter between poses.
- Exporting the camera, lights, and test objects into the game file.
- Animating at 60 fps then wondering why timing feels floaty at 30.

## Practice drill

In 30 minutes, animate a box jumping over a gap: crouch, launch, stretch mid-air, land
with squash, recover. Export it as a looping glTF and view it in a browser viewer to
confirm the loop.
