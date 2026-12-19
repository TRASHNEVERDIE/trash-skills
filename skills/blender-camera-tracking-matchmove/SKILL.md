---
name: blender-camera-tracking-matchmove
description: Track live-action footage in Blender and solve camera motion for seamless CG integration.
---

# Blender Camera Tracking Matchmove

Matchmove accuracy is measured in pixels: good tracks, correct lens data, and a solved scene scale
make CG sit in the plate instead of floating on it.

## When to use

- VFX shots inserting CG into footage
- Architectural visualization over drone video
- Product placement in handheld clips
- Set extension and cleanup work

## Workflow

1. Convert footage to image sequence; note frame rate, shutter, and any stabilization already applied.
2. Set camera focal length from metadata or estimate; wrong focal length ruins the solve.
3. Place manual tracks on high-contrast, static features spread across frame depth; avoid moving objects.
4. Track forward/backward, clean tracks with high error, keep at least 8 good tracks per frame span.
5. Solve camera; aim for solve error under ~0.5 px on clean footage.
6. Set scene scale and floor plane from known measurements or ground tracks.
7. Undistort using lens distortion model if straight lines bend in the plate.
8. Place a test cube/grid and render over plate to verify no sliding.
9. Refine with bundle adjustment after adding tracks in weak areas.
10. Export camera to the compositing/render scene with plate as background.

## Quality checks

- Solve error low and tracks stable
- Test object locked to plate, no swimming
- Floor plane matches real ground perspective
- Scale plausible for CG element size
- Distortion handled or documented
- Track markers avoid moving subjects

## Pitfalls

- Tracking reflections, shadows, or people
- Wrong frame rate shifting sync
- All tracks clustered in one depth plane
- Stabilized footage tracked as if raw
- Ignoring rolling shutter on fast pans
- Solving before cleaning bad tracks
