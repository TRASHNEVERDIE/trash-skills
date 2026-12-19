---
name: blender-video-sequencer-editing
description: Edit video in Blender's Video Sequencer with strips, transitions, audio sync, and color strips for quick cuts.
---

# Blender Video Sequencer Editing

The VSE is a capable offline editor inside your 3D tool: cut animatics, previs, and simple
deliverables without round-tripping to another app.

## When to use

- Animatics and previs assembly
- Quick social cuts of rendered shots
- Review edits with burned-in notes
- Simple multicam or screen recordings

## Workflow

1. Set scene frame rate/resolution to delivery spec before importing strips.
2. Import image sequences as strips; set strip frame offset to match shot numbering.
3. Cut on action and dialogue beats; use ripple trim to keep sync when shortening.
4. Add transitions (crossfade, wipe) sparingly; hard cuts are the default language.
5. Sync audio waveform to picture; add markers for beats and dialogue cues.
6. Use adjustment/color strips for global grade tweaks over multiple shots.
7. Proxy mode for 4K footage so scrubbing stays responsive.
8. Meta-strips group a shot's picture+audio for moving as one unit.
9. Render with correct codec/container and audio sample rate for the platform.
10. Archive the .blend with media paths relative for re-edits.

## Quality checks

- Cuts land on intended beats, audio in sync
- No black frames or duplicated frames at joins
- Transitions intentional, not default everywhere
- Export specs match platform requirements
- Proxies do not leak into final render
- Project relinks media after moving folders

## Pitfalls

- Frame rate mismatch causing drift
- Rendering proxies at final export
- Transitions hiding bad cut points
- Audio levels wildly uneven between clips
- Absolute media paths breaking the project
- Editing at delivery res with no proxies, unusable scrub
