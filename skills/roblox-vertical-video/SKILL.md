---
name: roblox-vertical-video
description: Render vertical short videos in a blocky game style entirely with code, at 1080x1920 for short-form platforms.
---

# Roblox Vertical Video

## When to use
- Promoting your own Roblox game with a short vertical clip.
- Telling a tiny story with blocky avatar-like characters.
- Making a loopable gag, build timelapse, or before/after reveal.
- Producing consistent daily shorts without recording gameplay.

## Format defaults
- Canvas 1080x1920 (9:16), 30 fps unless motion needs 60.
- Duration 7–30 seconds; one idea per video.
- Keep faces and action inside the central safe zone, clear of
  platform UI at the top, bottom, and right edge.
- Design the first frame as a thumbnail: it must read at small size.

## Core principle
Code-rendered blocky video wins on control, not fidelity. Simple
shapes, bold colors, snappy timing, and a readable joke beat a
faithful but muddy recreation of a real game scene.

## Workflow

### 1. Write the beat sheet
List shots with start times, for example: 0.0 hook (character
stares at a huge door), 1.5 attempt, 3.0 fail, 4.5 twist, 6.0
payoff and loop point. If the beat sheet is not funny or clear
on paper, rendering will not save it.

### 2. Build the scene in code
Use Three.js for a real 3D blocky world or Canvas 2D with drawn
rectangles for a flatter look. Build characters from boxes: head,
torso, arms, legs, each a named group you can rotate at joints.
Keep a palette file so every video in a series matches.

### 3. Animate with easing, not linear motion
Write small helpers: tween value over time with ease-out, bounce,
or overshoot curves. Blocky characters look alive through squash,
anticipation (crouch before jump), and held poses. Linear constant
movement reads as a slideshow.

### 4. Stage for vertical
Stack the composition vertically: sky or backdrop up top, action
in the middle third, ground and captions low. Move the camera
closer than feels natural; small characters vanish on phones.
Use depth cues sparingly — a darker background layer is enough.

### 5. Add text as a performer
Captions should appear word by word or line by line, timed to the
action, in a heavy rounded font with a dark outline. Never place
essential text in the bottom fifth where platform captions sit.
If the video works muted, it works.

### 6. Sound design the render
Layer simple effects: pop on appearance, whoosh on movement,
thud on landing, a short musical sting on the payoff. Keep levels
consistent across a series so viewers recognize the format. Use
only sounds you have rights to publish.

### 7. Render deterministically
Render frame by frame from a time parameter, not by capturing a
live animation, so dropped frames never enter the file. Export
frames or use a headless renderer, then assemble with ffmpeg:
H.264, yuv420p, faststart, and an audio track at 48 kHz.

### 8. Make it loop
End on a frame that connects to the opening pose or location.
A clean loop doubles watch time on short platforms and makes
gags feel endless. Check the seam frame by frame.

## Quality checks
- Watch at phone size, muted, once: story still clear?
- First second contains motion or a question, not a logo.
- No text hidden behind platform UI zones.
- Characters never clip through the floor or each other.
- File plays smoothly and audio does not clip.

## Common pitfalls
- Recreating trademarked avatar items or another game's map;
  build generic blocky characters and your own sets.
- Too many characters; two or three readable figures beat a crowd.
- Camera so wide the joke happens in a corner.
- Captions that lag the action by even half a second.
- Rendering at 60 fps with 30 fps animation steps, wasting size.
- Forgetting a cover frame; platforms may pick a blink frame.

## Deliverable
A 1080x1920 MP4, its beat sheet, and the scene code parameterized
so the next episode is a data change, not a rewrite.
