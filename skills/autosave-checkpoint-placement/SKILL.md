---
name: autosave-checkpoint-placement
description: Place autosaves and checkpoints to respect player time, tension, and learning without save-scumming exploits.
---

# Autosave and Checkpoint Placement

Place autosaves and checkpoints to respect player time, tension, and learning without save-scumming exploits.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Death sends players back through solved puzzles and cutscenes.
- Checkpoints before bosses force long runbacks.
- Players exploit saves to brute-force choices or loot.

## Inputs to gather

- Game structure: levels, open world, roguelike runs
- Death penalty philosophy
- Save slots and cloud-save constraints

## Workflow

1. **Save after irreversible beats.** Autosave after cutscenes, boss kills, and major choices.
2. **Checkpoint before challenge, not after tedium.** Respawn near the hard part with resources restored to a fair state.
3. **Snapshot resources fairly.** Respawn health/ammo prevents death spirals where each attempt starts weaker.
4. **Separate autosave from manual.** Rotating autosave slots so one bad save cannot trap the player.
5. **Block save-scumming where it matters.** Ironman options or choice-locking in narrative games, communicated upfront.
6. **Show save feedback.** Subtle icon when saving; never save during physics chaos or mid-cutscene.
7. **Test corruption paths.** Kill the game during save; verify backup slot recovery.

## Quality checks

- [ ] Death-to-retry time stays under the design budget.
- [ ] No checkpoint can respawn the player in an unwinnable state.
- [ ] Cutscenes before bosses are skippable or after the checkpoint.
- [ ] Save files survive crashes and version updates.

## Pitfalls

- Checkpointing with 5% health and no healing available.
- Autosaving right before an unavoidable death.
- One autosave slot overwritten at the worst moment.
- Saving enemy positions that ambush on load.

**Deliverable:** A checkpoint map per level with respawn state rules.
