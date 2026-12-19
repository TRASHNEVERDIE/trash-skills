---
name: blender-rendering
description: Light and render Blender scenes well, including practical headless rendering tips.
---

# Blender Rendering

## When to use

- A model is ready and needs a final image or animation.
- Renders look flat, noisy, too dark, or washed out.
- Rendering on a machine without a display, such as a server or a
  remote workstation, using Blender's command line.
- Choosing between the Eevee and Cycles engines for a given scene.

## Choose the engine

- Eevee: fast, real-time style rendering. Great for previews, stylized
  work, and animations on modest hardware. Lighting is approximated, so
  reflections and soft shadows need more manual help.
- Cycles: physically based path tracing. Slower, but realistic light,
  glass, and soft shadows come naturally. Needs more samples to clean
  up noise, or a denoiser.

Pick based on the look and the deadline, not habit. Many projects
preview in Eevee and finish in Cycles.

## Workflow

### 1. Set the camera first

- Frame the subject with a clear focal point and some breathing room.
- Use a focal length that suits the subject: longer for portraits and
  products to avoid distortion, wider for interiors and drama.
- Lock the camera once composition works; light for that view.

### 2. Light in layers

- Key light: the main source that shapes the subject and casts the
  defining shadows. Place it off-axis, not flat from the camera.
- Fill light: a weaker source or bounce that lifts shadows without
  erasing them.
- Rim or back light: separates the subject from the background.
- Environment: an HDRI or a simple world color gives believable ambient
  light and reflections. Keep its strength balanced with your lights.
- For interiors, area lights in windows plus a soft ambient usually
  reads better than many small point lights.

### 3. Tune materials for the light

- Roughness controls how sharp reflections are; most real surfaces are
  not perfect mirrors or perfect matte.
- Pure white and pure black materials look wrong; keep albedo values in
  a believable range.
- Check the scene in a neutral lighting setup if colors look off, so you
  fix the material rather than compensating with lights.

### 4. Set render quality

- Resolution: match the delivery need. Doubling resolution roughly
  quadruples render time in Cycles.
- Samples: raise them until noise is acceptable, and enable denoising
  to reach clean results sooner. Test a small region first.
- Use light clamping and caustics settings only when fireflies or glass
  artifacts actually appear; they trade realism for cleanliness.
- For animation, check a few frames across the shot, not only frame one.

### 5. Color management

- Use the standard filmic/AgX-style view transform for realistic scenes
  so highlights roll off instead of clipping to white.
- Adjust exposure in the render settings rather than overpowering
  lights; keep light ratios meaningful.

### 6. Headless rendering tips

Render without opening the interface, useful on servers and for batches:

```bash
blender -b scene.blend -o /path/to/output/frame_ -f 1
blender -b scene.blend -o /path/to/output/frame_ -a
```

- `-b` runs in background mode; `-f` renders one frame, `-a` renders
  the animation range set in the file.
- Set output path, format, resolution, and engine inside the file or
  with a small Python script passed via `--python`, so runs are repeatable.
- CPU rendering works anywhere; GPU rendering needs the right drivers
  and device settings configured, which headless machines may lack.
- Test one frame at final settings before committing to a long sequence,
  and estimate total time from that single frame.
- Write frames as an image sequence rather than straight to video, so a
  crash or power loss does not destroy the whole render.

### 7. Review and iterate

- Look at the render at delivery size, not zoomed to pixels.
- Check shadow direction consistency, contact shadows where objects meet
  the ground, and whether the subject separates from the background.
- Change one thing at a time between test renders.

## Quality checks

- [ ] Composition and camera were set before lighting was tuned.
- [ ] There is a clear key light and shadows have believable softness.
- [ ] Noise is acceptable at final size, with denoising if used.
- [ ] Highlights are not clipped and blacks are not crushed by accident.
- [ ] Output format, resolution, and frame range match the delivery need.
- [ ] A single test frame was checked before any long render.

## Common pitfalls

- Lighting before placing the camera, then relighting for the real view.
- One flat light from the camera direction, killing all form.
- Cranking samples to fix noise that a denoiser or better lighting
  would solve faster.
- Rendering straight to a video file and losing everything to a crash.
- Forgetting that headless machines may have no GPU, and planning
  render times around hardware that is not there.
- Judging color on an uncalibrated screen at maximum brightness.
