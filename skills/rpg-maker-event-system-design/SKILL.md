---
name: rpg-maker-event-system-design
description: Design RPG Maker events with switches, variables, self-switches, and common events for quests and cutscenes.
---

# RPG Maker Event System Design

Design RPG Maker events with switches, variables, self-switches, and common events for quests and cutscenes.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Maps are full of duplicated events that are hard to fix.
- Quests break because switch usage is undocumented.
- Cutscenes need to run once and never repeat.

## Inputs to gather

- Quest and story beats with their state changes
- Switch/variable naming convention
- Common actions reused across maps

## Workflow

1. **Reserve switch ranges.** Allocate numbered ranges per chapter/system and document them in a spreadsheet.
2. **Use self-switches for local state.** Chests and one-time NPC lines use self-switches, not global ones.
3. **Extract common events.** Inn rest, save prompts, and shop calls become common events with parameters via variables.
4. **Structure cutscenes as autorun pages.** Page conditions on story switches; final page sets the next switch and erases itself.
5. **Name every event.** Event names describe purpose (Quest01_Giver) so the map list is searchable.
6. **Guard parallel processes.** Parallel events check a condition and wait; never run heavy logic every frame.
7. **Playtest state paths.** Test entering maps before, during, and after each quest stage.

## Quality checks

- [ ] Every switch/variable is documented with owner and meaning.
- [ ] Cutscenes trigger exactly once from any entry direction.
- [ ] Fixing a common event fixes it everywhere.
- [ ] No parallel event measurably drops frame rate.

## Pitfalls

- Using global switches for every chest in the game.
- Copy-pasting a 40-command event to tweak one line.
- Autorun events with no exit condition soft-locking the game.
- Undocumented variables reused by two systems.

**Deliverable:** A switch/variable registry plus common-event library for the project.
