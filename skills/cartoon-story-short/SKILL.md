---
name: cartoon-story-short
description: Produce short vertical cartoon story videos with expressive characters moving through a simple 3D world, rendered with code.
---

# Cartoon Story Short

## When to use
- Mini stories with a beginning, twist, and punchline under a minute.
- Recurring characters in a small town, house, or school set.
- Dialogue-driven gags where facial expressions carry the joke.
- A series format needing new episodes from the same assets.

## Format defaults
- Vertical 1080x1920, 30 fps, 20–60 seconds.
- Simple 3D world (Three.js or similar) with flat-shaded colors.
- Two or three characters maximum per episode.
- Captions for every line; most viewers start muted.

## Core principle
Story beats spectacle. A tiny world with clear characters and a
real twist beats a big world where nothing happens. Write the
ending first, then build only what the ending needs.

## Workflow

### 1. Write a three-act micro-script
Act one: normal day plus a want. Act two: attempt and complication.
Act three: twist or payoff, ideally reusing an early detail.
Keep dialogue short enough to caption in two lines. Read it aloud
and time it; cut any line that does not change the story.

### 2. Design characters for expression
Build each character from primitives with a big head, simple body,
and a face made of movable parts: eyes, brows, mouth shapes.
Define an expression set (happy, shocked, smug, sad, dizzy) as
parameter presets. Give each character one silhouette trait and
one color so viewers identify them instantly.

### 3. Build one reusable set
A street corner, room, or yard assembled from boxes and cylinders
with flat materials. Dress it with a few props the story uses.
Reusing the set across episodes builds familiarity and saves
production time; change time of day or props to refresh it.

### 4. Block the shots
Plan camera positions per beat: wide to establish, medium for
dialogue, close-up for reaction. In vertical framing, stack
characters at different depths instead of side by side. Cut on
action and on punchlines; hold reactions a beat longer.

### 5. Animate performance, not just movement
Characters should lean, bounce, squash on landing, and gesture
while talking. Lip movement can be simple mouth-shape swaps
timed to syllables. Eye direction sells attention: look at what
the character is talking about.

### 6. Voice and sound
Use distinct voices per character, recorded or synthesized, with
consistent levels. Add cartoon effects sparingly: boing, pop,
record scratch for the twist. Music sets mood and should duck
under dialogue. Only publish audio you have rights to.

### 7. Captions as part of the comedy
Caption each line with speaker color coding, timed to the voice.
A delayed caption can itself be the joke, but default to sync.
Keep captions inside vertical safe zones.

### 8. Render deterministically
Drive everything from a timeline in code, render frames headlessly,
and assemble with ffmpeg (H.264, yuv420p, faststart). Export a
cover frame showing the most expressive reaction.

## Quality checks
- The twist is understandable muted, from captions and faces.
- Characters are distinguishable in silhouette and color.
- No shot lasts so long that energy dies; trim ruthlessly.
- Dialogue levels are even and effects never bury voices.
- The ending connects back to the opening detail.

## Common pitfalls
- Building a huge world for a 30-second joke.
- Characters with identical faces distinguished only by shirt.
- Explaining the twist in dialogue after showing it.
- Camera moves that make viewers seasick; prefer cuts.
- Copying characters, voices, or catchphrases from existing
  cartoons or games; invent your own cast.
- Forgetting the cover frame and letting the platform choose.

## Deliverable
A 1080x1920 MP4, the script with timings, and the reusable set
plus character rigs ready for the next episode.
