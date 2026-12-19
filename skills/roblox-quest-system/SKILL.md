---
name: roblox-quest-system
description: Design quests, missions, and reward loops that guide players through your own Roblox game.
---

# Roblox Quest System

## When to use

- New players wander without knowing what to do next.
- Your map has content nobody discovers.
- Daily or weekly missions need structure and fair rewards.
- Progression feels like grinding with no milestones.

## Quest anatomy

- Giver or source, objective, progress tracker, reward, and next hook.
- Objectives should teach one system at a time early on.
- Rewards mix currency, items, unlocks, and story beats.
- Every quest should answer "why should I care" in one line.

## Workflow

1. Map your game's systems in unlock order: move, earn, upgrade, explore, compete.
2. Write a main quest chain that walks players through that order.
3. Keep early quests under two minutes with visible progress counters.
4. Define quest data in a ModuleScript: id, title, objective type, target, reward.
5. Track progress on the server; clients only display it.
6. Support objective types you actually need: collect, defeat, visit, craft, talk.
7. Show a tracker UI with objective, progress, and a marker or hint.
8. Add quest givers with prompts and short dialogue, not text walls.
9. Balance rewards against normal earning so quests feel generous but not mandatory.
10. Add side quests for explorers and daily quests for returning players.
11. Cap daily quest rewards to prevent burnout farming.
12. Handle edge cases: abandoning, party progress, and objectives in other areas.
13. Test the chain as a new player and time each step.
14. Watch where players stall in analytics and shorten or clarify that step.
15. End each chain with a memorable reward and a teaser of what is next.

## Writing objectives

- Verbs first: "Collect 5 crystals," not "Crystals are needed."
- Name places the way the map signs name them.
- One objective per quest early; compound objectives later.
- Localize strings in tables if you support Indonesian and English.

## Quality checks

- [ ] Server validates completion and grants rewards once.
- [ ] Tracker updates immediately and survives rejoining.
- [ ] No quest requires a paid item to complete.
- [ ] Rewards are balanced against the wider economy.
- [ ] New players always know their next step.

## Pitfalls

- Fetch quests that only pad playtime.
- Daily quests so rewarding that skipping a day feels like punishment.
- Objectives in areas players cannot reach yet.
- Rewarding quest completion on the client.
- Writing lore nobody can read on a small screen.
