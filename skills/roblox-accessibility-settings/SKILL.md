---
name: roblox-accessibility-settings
description: Add accessibility settings to your own Roblox Studio game for vision, motion, audio, and input needs.
---

# Roblox Accessibility Settings

Accessibility settings widen your audience and reduce frustration for everyone. Offer options, persist them, default to readable and calm.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Adding settings for text size, flashing, motion, color, or subtitles
- Making horror, racing, or combat games more comfortable
- Persisting player preferences across sessions

## Workflow

1. Audit barriers: small text, color-only info, flashing, camera shake, loud peaks, precise timing, hold inputs, audio-only cues.
2. Vision: UI/text scale, high contrast, colorblind-safe palette; never color alone for rarity/team, add icons/labels/shapes.
3. Motion: reduce shake, FOV slider, disable head bob, reduced flashing/lightning, cutscene/vehicle comfort options.
4. Audio: music/SFX/voice sliders, subtitles for dialogue/key sounds, visual direction indicators for critical audio.
5. Input: remapping where feasible, toggle vs hold sprint/aim/block, larger touch buttons, aim assist, difficulty assists.
6. Gameplay assists: brightness/flashlight assist, checkpoint retry, extended timing windows; framed as options, not lesser mode.
7. Persistence: save per player (DataStore for cross-device), apply on join before gameplay.
8. Defaults: readable text, capped peaks, moderate shake, subtitles on for story; settings in main menu and pause.
9. Testing extremes: max text, no shake, muted+subtitles, colorblind simulation; game remains completable.

### Applying saved settings (client sketch)

```luau
local function applySettings(s)
  uiScale.Scale = s.uiScale or 1
  cameraShakeEnabled = not s.reduceMotion
  subtitleFrame.Visible = s.subtitles ~= false
  -- SoundGroup volumes from s.musicVolume / s.sfxVolume
end
```

## Quality checks

- [ ] Color never only signal for team/rarity/danger
- [ ] Flashing/shake reducible; volume peaks capped
- [ ] Subtitles/visual cues cover dialogue/critical sounds
- [ ] Text/UI scale does not break layout at extremes
- [ ] Settings persist and apply on join
- [ ] Completable muted, max text, reduced motion

## Pitfalls

- Settings buried until after players suffer
- Colorblind mode changing only one element
- Subtitles missing speaker names/key cues
- UI scale pushing buttons off-screen
- Assists disabling rewards without warning
- Testing only defaults, assuming options work
