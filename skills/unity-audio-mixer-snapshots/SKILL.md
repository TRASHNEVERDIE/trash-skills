---
name: unity-audio-mixer-snapshots
description: Use Unity Audio Mixer groups and snapshots for ducking, menus, and underwater or pause states.
---

# Unity Audio Mixer Snapshots

Snapshots turn audio state changes into smooth, designer-tunable transitions instead of scattered volume code.

## When to use

- Music should duck under dialogue or a big explosion
- Pause menu, underwater, or slow-motion needs a different mix
- Volume sliders for music, SFX, and voice must persist

## Workflow

1. **Group by player-facing buses**
   Create Music, SFX, Voice, and UI groups; every AudioSource routes to one group, never directly to Master.

2. **Expose parameters properly**
   Expose group volumes, convert slider 0-1 to decibels with log10, and clamp at -80 dB for true silence.

3. **Author snapshots per state**
   Make Default, Dialogue, Pause, and Underwater snapshots adjusting volumes, low-pass cutoff, and reverb send.

4. **Transition with intent**
   Use TransitionTo with 0.2-0.5 s for ducking and 1-2 s for ambience changes; instant cuts sound like bugs.

5. **Duck via sidechain or code**
   For dialogue, either sidechain compression on Music keyed by Voice, or code-driven snapshot blends by voice activity.

6. **Save mixer prefs**
   Persist exposed parameter values in PlayerPrefs and reapply after scene load, since mixer state resets with the asset.

## Quality checks

- Dialogue is intelligible over the loudest combat mix
- Pause snapshot muffles world audio but keeps UI clicks crisp
- Sliders at zero produce silence, at half produce roughly half loudness
- No clicks or pops during snapshot transitions

## Pitfalls

- Setting volume linearly in decibels, making the bottom half of the slider useless
- Routing some sources to Master so they ignore pause and ducking
- Snapshot transitions fighting each other from multiple scripts
- Forgetting that exposed parameters need exact string names in code
