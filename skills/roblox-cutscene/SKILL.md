---
name: roblox-cutscene
description: Build skippable in-game cinematic sequences with cameras and dialogue.
---

# Roblox Cutscene

Use this skill when creating cinematic moments in your own Roblox game:
intros, boss reveals, story beats, victory scenes, and guided tours.
A good cutscene is short, clear, and always respects the player's time.

## When To Use

- Introducing a world, character, boss, or new area.
- Showing an event players must understand before gameplay.
- Celebrating a win, unlock, or story milestone.
- Teaching through demonstration instead of text walls.

## Design Principles

- Every cutscene earns its length or gets cut.
- One idea per scene: meet, threat, reveal, or reward.
- Players can skip, especially on repeat viewing.
- Gameplay state is safe before, during, and after the scene.
- Subtitles carry meaning even with sound off.

## Planning Workflow

1. Write the beat sheet: shots, dialogue lines, and durations.
2. Storyboard camera angles roughly in the actual map.
3. Block character positions and movement paths.
4. Build camera path with parts or CFrame keyframes.
5. Add animation, dialogue UI, sound, and effects in layers.
6. Test skip, interruption, death, and leaving mid-scene.
7. Polish timing with fresh viewers who have not seen it.

## Camera Work

- Establish wide, then move closer for emotion or detail.
- Keep the subject framed with headroom; avoid cutting off heads.
- Slow pushes and pans feel cinematic; shaky moves need intent.
- Cut on action to hide transitions and keep energy.
- Return control with the camera behind the character, facing the goal.

Implement camera moves by tweening `Camera.CFrame` on the client while
`CameraType` is set to Scriptable, then restore Custom when done.

```lua
local camera = workspace.CurrentCamera
camera.CameraType = Enum.CameraType.Scriptable
-- tween between shot CFrames here
camera.CameraType = Enum.CameraType.Custom
```

## Dialogue And Subtitles

- Keep lines short enough to read at a relaxed pace.
- Show speaker name and portrait or color coding consistently.
- Advance lines automatically with enough time, or let players tap.
- Localize-ready text lives in one table, not scattered in scripts.
- Important instructions repeat in gameplay UI after the scene.

## Character Direction

- Use animations for gestures, reactions, and entrances.
- Move NPCs along paths with `Humanoid:MoveTo` or CFrame tweens.
- Face characters toward each other or the camera as shots require.
- Freeze or hide the player's character only when the story demands it.
- Multiplayer scenes decide: shared world event or per-player view.

## Multiplayer Considerations

- Per-player cutscenes must not block other players' gameplay.
- Shared cutscenes need a server timeline everyone follows.
- Late joiners should skip to current state, not restart the scene.
- Protect players from damage while they cannot control their character.
- Rewards trigger once per player, even if the scene is skipped.

## Sound And Music

- Duck gameplay music under dialogue, then restore it after.
- Use stingers for reveals and soft ambience for calm scenes.
- Keep volume balanced against normal gameplay sounds.
- Provide captions for meaningful non-speech audio.

## Skipping And Replay

- Show a clear skip prompt after a brief moment.
- Skipping sets the same flags and rewards as watching fully.
- Offer replay from a menu or NPC for story-focused players.
- First-time forced scenes stay very short, under a minute ideally.

## Technical Structure

- One cutscene module per scene with a timeline of steps.
- Steps are data: camera shot, line, animation, wait, effect.
- A runner executes steps and handles cleanup on skip or error.
- Cleanup always restores camera, controls, UI, and character state.
- Use `pcall` around scene playback so failures never trap players.

## Quality Checks

- Scene understandable with sound off and dialogue only.
- Skip works instantly at every point in the timeline.
- Camera never clips through walls or spins disorientingly.
- Controls and HUD return exactly as they were before.
- Death, respawn, or leaving mid-scene causes no broken state.
- Total length feels shorter than players expect, in a good way.

## Common Pitfalls

- Long unskippable intros that punish returning players.
- Camera paths built for one resolution that crop subjects on mobile.
- Dialogue advancing faster than anyone can read.
- Forgetting to re-enable controls after an error or skip.
- Cutscene logic mixed into gameplay systems, hard to maintain.
- Showing a cooler version of events than gameplay ever delivers.

## Polish Touches

- Letterbox bars or subtle vignette to signal cinematic mode.
- Depth of field and color correction shifts for mood.
- Small environmental motion: banners, rain, crowd reactions.
- End on a clear gameplay goal so momentum carries forward.
