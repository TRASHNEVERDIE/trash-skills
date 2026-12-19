---
name: threejs-3d-scenes
description: Build interactive 3D scenes in the browser with Three.js, loading models, lights, and simple controls.
---

# Three.js 3D Scenes

Three.js puts 3D on any phone browser without an app install. That makes it perfect for
portfolios, product viewers, and small web games. Keep scenes light, test on a real
phone early, and remember loading time is part of the experience.

## When to use

- You want a portfolio piece people can open from a link.
- A product, character, or room should be orbitable in a browser.
- A mini web game or interactive poster needs real 3D.
- You exported a glTF from Blender and want to show it off.
- A landing page needs a subtle animated 3D hero object.

## Setup and inputs

- A code editor and a local server (file URLs block model loading).
- A glTF/GLB model, ideally under a few megabytes.
- Three.js from CDN or npm, with OrbitControls if needed.
- A phone on the same Wi-Fi for real-device testing.
- Compressed textures (WebP or KTX2) for faster loading.

## Workflow

1. **Create scene, camera, renderer.** Set a sensible field of view (45-60), size the renderer to the window, and handle resize events.
2. **Add lights with intent.** Start with hemisphere light for base fill plus one directional light with shadows; add points only where needed.
3. **Load the model.** Use GLTFLoader, center the model, scale it to known units, and show a loading indicator while it downloads.
4. **Frame the subject.** Position the camera so the model fills the view with margin; set controls target to the model center.
5. **Limit controls kindly.** Clamp polar angle and zoom distance so users cannot get lost under the floor or inside the mesh.
6. **Animate in the render loop.** Use requestAnimationFrame, rotate or play model animations with a mixer, and use delta time for frame-rate independence.
7. **Optimize for phones.** Cap pixel ratio at 2, reuse geometries/materials, and reduce shadow map size on small screens.
8. **Handle failure.** If WebGL or the model fails, show a fallback image and message instead of a blank page.
9. **Deploy and test the link.** Publish to static hosting, open on a mid-range Android phone, and time the first meaningful frame.

## Worked example

A rotating sneaker viewer: GLB model on a soft ground shadow, drag to orbit, buttons to
switch colorways by swapping material color, and an auto-rotate that pauses when
touched.

## Quality checks

- [ ] Scene loads in a few seconds on mobile data, not just Wi-Fi.
- [ ] Orbit and pinch zoom feel smooth without page scrolling fights.
- [ ] Model is centered and framed on portrait and landscape screens.
- [ ] Shadows ground the object without heavy performance cost.
- [ ] Fallback message appears if the model path is wrong.
- [ ] No console errors on a fresh load in an incognito window.

## Pitfalls

- Testing only on a powerful desktop and shipping a slideshow to phones.
- Uncapped pixel ratio melting low-end GPUs and batteries.
- Huge uncompressed textures delaying first paint.
- Forgetting resize handling, so rotation breaks the canvas.
- Loading models from file:// and blaming Three.js for CORS errors.
- Adding post-processing before the base scene runs well.

## Practice drill

Build a one-object viewer: your Blender model, orbit controls, one button toggling
wireframe, one toggling auto-rotate. Ship the link and ask a friend to open it on their
phone.
