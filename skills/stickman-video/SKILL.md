---
name: stickman-video
description: Draw and animate stickman cartoon shorts with code, using simple lines, strong poses, and comic timing.
---

# Stickman Video

## When to use
- Quick gag shorts, relatable everyday humor, or reaction videos.
- Explaining an idea where charm matters more than detail.
- A repeatable series format that must be cheap to produce.
- Storyboards or animatics before a bigger production.

## Format defaults
- Vertical 1080x1920 for shorts; 1920x1080 also works for longer.
- 24 or 30 fps, but pose changes can run at 12 fps for snap.
- White or single-color background, black lines, one accent color.
- 5–20 seconds per gag; longer needs a real story structure.

## Core principle
A stickman has no face detail and no costume, so everything is
pose and timing. If the silhouette does not tell the story, no
amount of decoration will fix it.

## Workflow

### 1. Write the gag in three beats
Setup, escalation, payoff. Example: character waters a plant,
plant grows huge, character is now the one being watered.
Draw three thumbnail poses first; if they read, build the video.

### 2. Define the rig
Model the figure as joints: head center, neck, shoulders, elbows,
hands, hips, knees, feet. A pose is a set of joint positions or
angles. Keep proportions fixed across the series so the character
is recognizable: head size and limb lengths are the design.

### 3. Draw with round caps and consistent weight
Use Canvas 2D or SVG paths with round line caps and joins.
Line weight around 10–14 px at 1080 wide reads bold on phones.
Slight hand-drawn wobble (tiny noise on joints) adds life; keep
it subtle so it does not look like a rendering bug.

### 4. Animate pose to pose
Define key poses with times, then interpolate joints between them
with easing. Hold the payoff pose longer than feels necessary —
comedy lives in the hold. Add anticipation: a lean back before a
run, a crouch before a jump, arms windmilling before a fall.

### 5. Use the whole frame
Stickmen can stretch, squash, flatten against walls, and break
the frame edge. Exaggerate beyond anatomy: a head that grows with
an idea, legs that spin like wheels. Restraint is the enemy here.

### 6. Props as simple shapes
A door is a rectangle, a car is two circles and a box. Draw props
in the same line weight, fill sparingly with flat color. One
colored prop per scene directs the eye to what matters.

### 7. Faces with minimal marks
Eyes as dots, mouth as a short curve or line. Change only the
mouth and eyebrow angle for emotion; add sweat drops, hearts, or
anger marks as floating symbols. Keep expressions big.

### 8. Sound and text
Pop, slide-whistle, and thud effects sell physical comedy.
Captions or a single punchline word can land the joke, timed to
the payoff frame. Music should be light and loopable, and always
licensed for the platform you publish on.

### 9. Render
Step time deterministically, draw each frame to an offscreen
canvas, and encode with ffmpeg to H.264 MP4. Export a cover
frame from the most expressive pose.

## Quality checks
- Squint test: silhouettes tell the story without sound.
- No joint bends the wrong way unless it is the joke.
- Line weight and head size match earlier episodes.
- Payoff lands before attention fades — usually under 3 seconds
  of setup for a short gag.
- Loop seam is clean if the gag is designed to repeat.

## Common pitfalls
- Interpolating every joint linearly, producing rubbery swimming
  instead of snappy cartoon motion.
- Too much background detail competing with a minimal character.
- Text explaining the joke before the visual payoff.
- Inconsistent proportions between scenes.
- Copying a famous stickman series' exact character design or
  signature gags; make your own proportions and humor.

## Deliverable
An MP4 short, the pose/timing data for reuse, and a cover frame.
