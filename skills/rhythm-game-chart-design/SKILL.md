---
name: rhythm-game-chart-design
description: Chart notes to music with difficulty curves, patterns, and readability for rhythm games.
---

# Rhythm Game Chart Design

Chart notes to music with difficulty curves, patterns, and readability for rhythm games.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Charts feel random against the music
- Difficulty spikes from one pattern type
- Notes are unreadable at speed

## Workflow
1. **Map the song structure** — Intro, verse, chorus, bridge; chart density follows musical intensity.
   Verify this step in a playable build or simulation before moving on.
2. **Note placement on beats** — Snap to the grid the music uses, accent strong beats, follow a lead instrument.
   Verify this step in a playable build or simulation before moving on.
3. **Pattern vocabulary** — Streams, jumps, holds, and chords each test a skill; introduce one at a time.
   Verify this step in a playable build or simulation before moving on.
4. **Difficulty by density and complexity** — Raise notes per second and pattern variety separately across levels.
   Verify this step in a playable build or simulation before moving on.
5. **Readability** — Consistent scroll speed options, note colors by type, and spacing that shows rhythm visually.
   Verify this step in a playable build or simulation before moving on.
6. **Judgment windows** — Perfect/great/good timing in milliseconds, with early/late feedback for learning.
   Verify this step in a playable build or simulation before moving on.
7. **Fail and recovery** — Health or score systems forgive a missed section without ending the song instantly.
   Verify this step in a playable build or simulation before moving on.
8. **Playtest with sound off and on** — Charts should make sense visually and feel musical with audio.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Notes land on audible beats and accents
- [ ] Each difficulty adds one new pattern type
- [ ] Timing feedback teaches correction
- [ ] Density matches song intensity

## Pitfalls
- Charting every instrument at once
- Off-beat notes with no musical cue
- Difficulty from unreadable speed alone
- Punishing one miss with instant failure

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
