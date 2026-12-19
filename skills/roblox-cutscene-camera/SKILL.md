---
name: roblox-cutscene-camera
description: Create cutscene camera sequences for your own Roblox Studio game with tweens, skipping, and player control handoff.
---

# Roblox Cutscene Camera

Cutscenes borrow the camera; return it cleanly. Script shots as data, allow skipping, never leave a player stuck without controls.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Adding intro, boss, or story cutscenes to your own game
- Tweening camera between shots with easing and focus targets
- Handling skip, multiplayer, and control restore

## Workflow

1. Storyboard as data: camera CFrame/target, duration, easing, FOV, look-at, subtitle line per shot.
2. Camera: CameraType Scriptable on client, TweenService tween of CFrame/FOV, restore Custom + subject on end/skip.
3. Player state: freeze/hide character as needed, disable controls, always restore in cleanup function.
4. Skip: hold-to-skip/button after short delay, per-player in multiplayer; skip triggers same cleanup/story flags as watching.
5. Multiplayer: per-player local vs shared event; do not freeze others for one player's story moment unless designed.
6. Audio/subtitles: music/voice, ducking, captions for key sounds; keep under 60s unless skippable chapters.
7. Safety: death/respawn/leave mid-cutscene runs cleanup; timeout failsafe.
8. Camera craft: no wall clipping (check shots in Studio), ease in/out, readable holds, no rapid spinning.
9. Test skip at every shot, respawn during, mobile aspect, joining mid-event.

### Shot tween with cleanup (client sketch)

```luau
local camera = workspace.CurrentCamera
local function playShot(shot)
  camera.CameraType = Enum.CameraType.Scriptable
  local tween = TweenService:Create(camera,
    TweenInfo.new(shot.duration, Enum.EasingStyle.Quad, Enum.EasingDirection.InOut),
    {CFrame = shot.cframe, FieldOfView = shot.fov or 70})
  tween:Play(); tween.Completed:Wait()
end
local function cleanup()
  camera.CameraType = Enum.CameraType.Custom
  camera.FieldOfView = 70
end
```

## Quality checks

- [ ] Skip works anytime, restores controls/camera/FOV
- [ ] Death/respawn/leave cannot soft-lock player
- [ ] Shots do not clip geometry or spin nauseatingly
- [ ] Subtitles cover dialogue and key sounds
- [ ] Others not frozen by one player's cutscene
- [ ] Length respects time; story-critical scenes replayable

## Pitfalls

- Forgetting to restore CameraType
- Unskippable long cutscene every respawn/rejoin
- Camera tween through walls, checked only in edit mode
- Disabling controls with no cleanup on error
- FOV changes persisting after cutscene
- Server forcing all clients Scriptable without skip
