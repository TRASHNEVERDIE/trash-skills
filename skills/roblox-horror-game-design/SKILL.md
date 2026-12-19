---
name: roblox-horror-game-design
description: Design a tense, fair horror experience in your own Roblox Studio game using lighting, sound, pacing, and monster AI.
---

# Roblox Horror Game Design

Horror is pacing and information control, not just darkness. Give players a clear goal, limited tools, and readable danger cues so fear feels fair rather than random.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Building a horror map, chapter, or monster encounter in your own game
- Tuning lighting, jumpscares, flashlight, or chase sequences
- Making horror playable on mobile and for younger audiences

## Workflow

1. Write the loop in one sentence: e.g. collect 6 fuses, restore power, escape; every scare should push toward or block that goal.
2. Block out the map with loops and hiding spots (lockers, under tables), at least two routes out of every room, and landmarks for low-light navigation.
3. Lighting: low Ambient, Fog, and Atmosphere in Lighting service; test at default Brightness. Use shadow-casting PointLights sparingly and bake mood with materials/color correction.
4. Sound: ambient loop, distant cues, proximity heartbeat/stinger via SoundService groups; keep hierarchy so the monster cue is learnable and not ear-splitting.
5. Monster AI on server: Patrol, Investigate (noise), Chase (line-of-sight + distance), Search, Cooldown. Use PathfindingService and stuck-recovery only out of player sight.
6. Player tools: flashlight (SpotLight on client, battery on server), sprint with stamina, crouch reducing detection radius; minimal HUD for stamina/battery.
7. Scares: build tension (silence, flicker, distant sound), then release; limit hard jumpscares, telegraph lethal danger, never punish during an unskippable cutscene.
8. Accessibility: brightness/flashlight assist, reduced-jumpscare toggle, subtitles for key sounds, co-op scaling via more objectives not just monster health.
9. Playtest: can a tester find the objective, hide successfully, and explain why they died? Fix unfair deaths first.

### Detection check (server sketch)

```luau
local function canSee(monster, player)
  local root = player.Character and player.Character:FindFirstChild('HumanoidRootPart')
  if not root then return false end
  local dist = (root.Position - monster.Position).Magnitude
  local radius = player:GetAttribute('Crouching') and 18 or 40
  if dist > radius then return false end
  local params = RaycastParams.new()
  params.FilterDescendantsInstances = {monster.Parent}
  local hit = workspace:Raycast(monster.Position, root.Position - monster.Position, params)
  return hit and hit.Instance:IsDescendantOf(player.Character)
end
```

## Quality checks

- [ ] Objective, danger cue, and escape route are readable in low light
- [ ] Deaths feel explainable: cue was seen/heard and counterplay existed
- [ ] Monster cannot camp spawn/objective forever; it has cooldown/search
- [ ] Flashlight, stamina, and monster state cannot be spoofed by client
- [ ] Audio peaks capped; key cues have visual/subtitle alternatives
- [ ] Runs on a low-end phone: light/shadow count is budgeted

## Pitfalls

- Pitch-black maps where players raise brightness or quit
- Random teleporting monster that kills without cue or counterplay
- Loud jumpscare as the only scare, repeated until annoying
- Client-owned monster movement desyncing between players
- Locking players in a room with no hiding spot or exit during a chase
- Graphic content beyond the experience age rating and Roblox policy
