---
name: obs-scene-collection-design
description: "Design an OBS scene collection with clean switching, overlays, and backup scenes for live shows."
---

# Obs Scene Collection Design

Design an OBS scene collection with clean switching, overlays, and backup scenes for live shows.

## When to use

- Setting up or cleaning up a streaming layout before going live
- You want a repeatable, honest process rather than improvising each time.
- The result will be judged by viewers on clarity, trust, and finish quality.

## Workflow

1. List every show state: starting, main, guest, break, ending.
2. Build one base scene and reference it inside others to avoid drift.
3. Name sources consistently so filters copy cleanly.
4. Add a plain backup scene with only camera and mic.
5. Test every transition with audio playing, not muted.

## Quality checks

- [ ] Switching scenes never drops the microphone.
- [ ] Text overlays readable at 720p preview.
- [ ] Backup scene reachable in one click.
- [ ] No source shows private desktop content.

## Pitfalls

- **Duplicated sources**: edits apply to only one scene.
- **Too many nested scenes**: lag and confusion.
- **Untested transitions**: audio pops live.
- **Desktop capture left on**: privacy leak.

## Inputs to prepare

- The goal of this specific video and who it is for, in one sentence.
- Source footage, audio, graphics, and any permissions or licenses involved.
- Target platform, aspect ratio, length, and deadline before production starts.

## Notes

- Grow honestly: no fake engagement, bought views, or misleading packaging.
- Keep consent, disclosure, and safety visible whenever people, products, or places are involved.
- Review the finished piece once on a phone with sound on and once muted before publishing.
