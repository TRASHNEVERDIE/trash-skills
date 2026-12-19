---
name: unity-game-basics
description: Build a small, playable Unity game with clean scenes, prefabs, input, and a working build.
---

# Unity Game Basics

Use this for a first complete Unity project: one core loop, a few scenes, and an exportable build rather than disconnected experiments. Prefer built-in systems and simple components until a real need appears.

## When to use

- Starting a new Unity project or rescuing a messy prototype scene.
- Choosing project structure, scenes, prefabs, and script responsibilities.
- Wiring player movement, camera, collectibles, win/lose state, and restart.
- Preparing a first Windows, WebGL, or Android test build.

## Workflow

1. **Pin the target** — Write the platform, Unity version, render pipeline (Built-in/URP/HDRP), and input method before creating assets.
   - Record them in a README so package and shader choices stay consistent.

2. **Set up folders** — Create Assets/Scenes, Scripts, Prefabs, Materials, Audio, and Art; keep third-party imports in their own folder.
   - Avoid loose files at the Assets root.

3. **Build greybox scenes** — Make Menu, Game, and Results scenes from primitives first, with correct scale (1 unit = 1 metre).
   - Play the loop before importing final art.

4. **Split scripts by job** — Give movement, health, spawning, UI, and game state separate MonoBehaviour components with serialized references.
   - Avoid a single GameManager that knows everything.

5. **Use prefabs and variants** — Turn repeated objects (enemy, coin, door) into prefabs; use variants for colour or stat changes.
   - Edit the prefab, not ten scene copies.

6. **Wire input deliberately** — Use the Input System action map for Move/Jump/Interact and test keyboard plus gamepad if promised.
   - Never hard-code KeyCode checks in five scripts.

7. **Add state and restart** — Implement score, timer or lives, win/lose conditions, pause, and scene reload that resets all state.
   - Test restart three times in a row.

8. **Build early** — Make a development build, run it outside the Editor, and fix missing references, resolution, and quit behaviour.
   - Keep a dated build folder for testers.

## Quality checks

- [ ] A fresh player can start, play, win or lose, and restart without Editor help.
- [ ] No console errors or missing-script warnings in Play mode.
- [ ] Prefabs update all instances; no duplicated scene objects drift apart.
- [ ] Frame rate is stable on the target device at the target resolution.
- [ ] The build runs on a clean machine or browser profile.

## Pitfalls

- **Tutorial soup**: Copying systems from different tutorials creates conflicting managers; pick one architecture and adapt.
- **Scene as storage**: Storing unique logic only in a scene makes reuse impossible; prefab anything repeated.
- **Update polling**: Checking FindObjectOfType or GetComponent every frame wastes performance; cache references in Awake.
- **Physics in Update**: Moving Rigidbodies in Update causes jitter; use FixedUpdate and forces/velocity.
- **Building last**: Export problems found at deadline are expensive; build on day one.
