---
name: game-audio-implementation
description: Implement game audio with buses, spatialisation, adaptive music, and performance-safe playback.
---

# Game Audio Implementation

Game audio is a system, not a folder of wav files: buses, mixing priorities, spatial rules, and state-driven music decide whether sound helps or annoys. Implement early, with placeholders if needed.

## When to use

- Adding sound effects, music, ambience, and voice to a game.
- Setting up audio buses, ducking, reverb zones, and 3D spatial audio.
- Building adaptive music that reacts to combat, exploration, or danger.
- Fixing clipping, repetition fatigue, missing sounds, and performance spikes.

## Workflow

1. **Plan the audio list** — Every player action, enemy cue, UI event, ambience, and music state, with priority and variation count.
   - Gameplay-critical cues (damage, warnings) outrank decoration.

2. **Set up buses** — Master, Music, SFX, Voice, Ambience, UI with separate volume sliders and a limiter on master.
   - Players must control music and effects independently.

3. **Use variation and randomisation** — Multiple samples per frequent sound, slight pitch/volume randomisation, and cooldowns to prevent machine-gun repetition.
   - Footsteps and hits fatigue fastest.

4. **Spatialise deliberately** — 3D attenuation curves, occlusion where feasible, and non-spatial playback for UI and player-critical cues.
   - Test with headphones and laptop speakers.

5. **Implement adaptive music** — Layers or stems crossfaded by game state (explore/combat/boss), quantised to bars where musicality matters.
   - Transitions should feel composed, not abruptly switched.

6. **Duck and prioritise** — Voice and warning cues duck music/SFX briefly; cap simultaneous voices with priority stealing.
   - Clipping and mud come from everything playing at once.

7. **Stream and compress wisely** — Short SFX in memory, long music/ambience streamed; choose formats per platform.
   - Loading hitches often trace to uncompressed audio.

8. **Test the mix in gameplay** — Play the busiest and quietest scenes, check loudness consistency, subtitles for voice, and visual cues for critical audio.
   - Audio-only warnings exclude deaf players; pair with visuals.

## Quality checks

- [ ] Every core action and warning has clear, non-fatiguing sound.
- [ ] Music, SFX, voice, and UI volumes are independently adjustable.
- [ ] No clipping or mud in the busiest scene; limiter rarely engages.
- [ ] Critical cues have visual equivalents and voice has subtitles.
- [ ] Audio memory and CPU stay within platform budgets.

## Pitfalls

- **One sample for everything**: Identical repeated sounds fatigue within minutes; add variations.
- **No bus structure**: Balancing individual sounds without buses becomes unmaintainable.
- **Music too loud**: Default mixes bury dialogue and cues; mix at conversation level.
- **Spatialising UI**: Menu sounds panning with camera position confuse players.
- **Audio at the end**: Retrofitting cues after levels are built misses design feedback loops.
