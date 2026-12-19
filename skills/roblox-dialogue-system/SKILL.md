---
name: roblox-dialogue-system
description: Build an NPC dialogue system for your own Roblox Studio game with branching choices, quests, and localization hooks.
---

# Roblox Dialogue System

Dialogue is data plus presentation: conversations as tables, clean UI, server owns quest/reward consequences.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Adding NPC conversations, branching choices, or quest dialogue
- Implementing typewriter text, portraits, and choice buttons
- Connecting dialogue to quests, shops, or cutscenes

## Workflow

1. Data format: nodes {id, speaker, textKey, choices {textKey,next,condition,action}}; text in localization tables from start.
2. Trigger: ProximityPrompt/click with distance check; client opens UI, server validates proximity for quest/item actions.
3. Presentation: nameplate, portrait, typewriter with skip, large mobile choice buttons, keyboard/gamepad navigation.
4. Conditions: quest stage, item, level, flags; client evaluates display, server re-validates consequences.
5. Actions: start/complete quest, open shop, give item, teleport, cutscene; each a server-validated intent.
6. Flags: per-player story flags in DataStore; greetings change after key events; no unskippable repeats.
7. Writing: short lines, distinct voices, choices differing in outcome/flavor, no fake identical loops.
8. Accessibility: text size, typewriter speed/instant, high-contrast box, subtitles matching voice.
9. Test every branch: dead ends, missing next, impossible conditions, dialogue while dead, two players same NPC.

### Dialogue node data (sketch)

```luau
local Dialogue = {
  start = {speaker='Mara', textKey='mara_intro', choices={
    {textKey='mara_help', next='quest_offer'},
    {textKey='mara_bye', next=nil},
  }},
  quest_offer = {speaker='Mara', textKey='mara_quest', action='offer_quest_fuses'},
}
```

## Quality checks

- [ ] Every choice leads somewhere valid or ends cleanly
- [ ] Quest/item consequences server-validated
- [ ] Dialogue skippable and readable on mobile
- [ ] Text keys ready for localization
- [ ] Repeat conversations acknowledge progress
- [ ] Two players talk to same NPC independently

## Pitfalls

- Client granting quest rewards from dialogue actions
- Long unskippable typewriter on repeat visits
- Choices too small/overlapping on phones
- Hard-coded strings making translation a rewrite
- Impossible branch conditions soft-locking quests
- Dialogue triggering through walls, no distance check
