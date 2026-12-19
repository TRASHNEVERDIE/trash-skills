---
name: sound-design-game
description: Design game sound effects and ambiences that give clear feedback, fit the art style, and are made from owned or licensed sources.
---

# Sound Design Game

Game audio is information: hits, pickups, danger, and success must be readable in a noisy mix, not just pleasant alone.

## When to use

- Creating sound effects for an indie game or prototype.
- Sounds feel generic, harsh, or inconsistent with visuals.
- Planning UI, character, environment, and feedback sounds.
- Recording and synthesising original effects on a budget.
- Implementing audio so it varies and does not fatigue players.

## Workflow

1. **List sounds by game function.** UI, player actions, enemies, pickups, environment, success and failure. Feedback sounds first.
2. **Define a sonic palette.** Realistic, retro, cute, dark. Every sound should feel from the same world.
3. **Source legally.** Record your own foley, synthesise, or use licensed libraries. Track licences per asset.
4. **Record foley creatively.** Vegetables, tools, cloth, water, and household objects cover most needs with close miking.
5. **Layer for character.** Transient for impact, body for weight, tail for space. Three layers beat one loud sample.
6. **Design feedback hierarchy.** Important cues (damage, low health) cut through; ambience stays low and loopable.
7. **Create variations.** 3-5 versions of frequent sounds (footsteps, hits) with slight pitch variation in engine.
8. **Make clean loops.** Ambience and engine loops crossfaded, no clicks, tested for minutes not seconds.
9. **Mix for gameplay.** Duck music under critical cues, limit harsh frequencies, test on laptop speakers.
10. **Implement with parameters.** Distance attenuation, occlusion, and randomisation via engine or middleware.
11. **Playtest with sound on and off.** If players miss information muted, add visual redundancy; if annoyed, rebalance.
12. **Document assets and licences.** Source, licence, and modifications per file for future commercial release.

## Quality checks

- [ ] Every key gameplay event has a clear audio cue.
- [ ] Sounds share a consistent palette and style.
- [ ] Frequent sounds have variations to avoid fatigue.
- [ ] Loops are seamless and click-free.
- [ ] Critical cues remain audible over music and ambience.
- [ ] All samples are owned, recorded, or licensed with records kept.
- [ ] Audio tested on small speakers and headphones.
- [ ] Implementation includes distance and volume behaviour.

## Pitfalls

- Using ripped sounds from commercial games or films.
- One identical sample for every footstep and hit.
- Ambience so loud it masks gameplay information.
- Harsh high frequencies that fatigue players within minutes.
- Designing sounds in isolation, never in the actual mix.
- Ignoring loudness consistency across UI and world sounds.
- No licence records, blocking commercial release later.
- Copying a famous game's signature sounds.
