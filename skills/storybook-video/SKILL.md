---
name: storybook-video
description: Create flat 2D storybook-style animated shorts with layered paper-cut scenes, gentle motion, and narration.
---

# Storybook Video

## When to use
- Children's tales, fables, and gentle moral stories.
- Calm bedtime or classroom content.
- Brand stories that want warmth instead of spectacle.
- Poems and short narratives adapted for vertical video.

## Format defaults
- Vertical 1080x1920 for shorts; landscape suits read-aloud use.
- 24 fps is plenty; slow pans and drifts define the style.
- Soft palette, textured paper feel, rounded shapes.
- 30–90 seconds for a complete mini-story.

## Core principle
A storybook video is a picture book that breathes. Each scene is
one composed illustration; motion is a gentle suggestion — a
swaying tree, drifting clouds, a character bobbing as it walks —
never a cartoon chase.

## Workflow

### 1. Adapt the story to scenes
Break the tale into 6–12 scenes, each one sentence of narration
and one illustration. Cut subplots ruthlessly. The final scene
should visually echo the first so the story feels whole.

### 2. Design characters as simple shapes
Build each character from flat vector shapes: body, head, simple
limbs, one distinguishing feature (a red scarf, a tall hat).
Keep silhouettes distinct so young viewers track who is who.
Define a small set of expressions: neutral, happy, worried,
surprised, sleepy.

### 3. Build layered scenes
Separate every scene into background, midground, and foreground
layers in code (SVG groups or Canvas layers). Slight parallax
during a slow camera pan creates depth without 3D. Foreground
elements like grass tufts or a window frame sell the diorama feel.

### 4. Add paper texture honestly
A subtle noise or fiber overlay at low opacity unifies flat
colors. Soft drop shadows offset by a few pixels suggest cut
paper. Avoid heavy gradients; storybook flatness is the charm.
Keep texture identical across scenes for a single-book feel.

### 5. Animate gently and loopably
Idle motions on sine curves: breathing scale, tail wag, leaf
sway, water shimmer. Walk cycles as simple leg swings with a
body bob. Scene transitions as page turns, soft fades, or a
foreground wipe shaped like a hill or cloud.

### 6. Narration and pacing
Record or synthesize a warm, slow narration with pauses between
scenes. Let illustrations arrive slightly before the words that
describe them. Music: sparse piano or music-box tones, low in
the mix, licensed for your use. Silence is allowed; not every
second needs sound.

### 7. Text on screen
Show the narration as captions in a friendly rounded font, or
as a storybook line at the bottom of the frame. Highlighting
words as they are spoken helps early readers. Keep text clear
of the illustration's focal point.

### 8. Render
Draw frames deterministically from scene timelines, encode with
ffmpeg to H.264 MP4, and export a cover frame from the most
inviting scene. Check colors on a phone; soft palettes can wash
out on bright screens, so keep contrast gentle but present.

## Quality checks
- A child could retell the story from the pictures alone.
- Characters look identical in every scene.
- Motion never distracts from narration.
- Captions match narration word for word.
- No scene is so dark or pale that shapes disappear.

## Common pitfalls
- Over-animating until it becomes a generic cartoon.
- Copying illustrations or text from a published picture book;
  write original stories or use public-domain tales with your
  own artwork.
- Too many characters for a short runtime.
- Narration faster than the pictures can be absorbed.
- Inconsistent texture or palette between scenes, breaking the
  single-book illusion.

## Deliverable
The MP4, scene illustrations as reusable layered assets, and the
narration script with scene timings.
