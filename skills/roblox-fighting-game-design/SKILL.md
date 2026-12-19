---
name: roblox-fighting-game-design
description: Design fair, readable fighting combat for your own Roblox Studio game with combos, blocking, and server validation.
---

# Roblox Fighting Game Design

Fighting games need readable startup, active, and recovery frames, plus server authority on hits. Make losing understandable: what hit them and what to do next.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Building melee, arena, or 1v1 fighting in your own game
- Designing combos, blocking, dodging, stamina, or knockback
- Balancing characters, movesets, or ranked duels

## Workflow

1. Define core kit first: light, heavy, block, dodge/dash, one special; add complexity only after these feel responsive.
2. Frame data per move: startup, active, recovery, damage, range, knockback, stamina cost; shared ModuleScript so client animation and server hit window agree.
3. Input buffering: client animates immediately, sends intent; server checks cooldown, stamina, state (not stunned/dead), then opens hit window.
4. Hit detection on server: workspace:GetPartBoundsInBox or raycast during active frames, once per target per swing; never trust a client-sent victim list.
5. Defense: block reduces damage and stops combo continuation, dodge i-frames with cooldown, parry window generous enough for 100-200ms ping.
6. Combo rules: diminishing hitstun or combo breaker so infinite stunlock is impossible; cap combo damage, knockback resets neutral.
7. Health/rounds: best-of rounds, round timer, spawn protection, spectator state; server owns health.
8. Balance: trade speed, range, damage, health; track win rate per character in playtests, not just damage numbers.
9. Feedback: hit sparks, sound, brief hitstop/shake on client; keep effects short so readability survives team fights.

### Server hit window (sketch)

```luau
local function swing(player, moveId)
  local move = Moves[moveId]; if not move then return end
  if not consumeStamina(player, move.cost) then return end
  task.wait(move.startup)
  local root = getRoot(player); if not root then return end
  local box = root.CFrame * CFrame.new(0, 0, -move.range/2)
  for _, part in ipairs(workspace:GetPartBoundsInBox(box, Vector3.new(4,5,move.range))) do
    applyHitOnce(player, part, move)
  end
end
```

## Quality checks

- [ ] Every move has clear startup/recovery and a punish window
- [ ] No infinite combo: hitstun decays or a breaker exists
- [ ] Hits, stamina, cooldowns, health decided on server
- [ ] Block/dodge work at realistic ping, not only Studio solo
- [ ] Losing player can name the counterplay to what beat them
- [ ] Effects do not hide the next attack's startup

## Pitfalls

- Client telling server who it hit and for how much damage
- Hitboxes far larger than visible weapon or fist
- Stun-lock combos and one-button spam with no stamina/recovery
- Animations mismatching hit timing, so hits feel random
- Knockback launching players through walls unintentionally
- Balancing only by damage while ignoring range and speed
