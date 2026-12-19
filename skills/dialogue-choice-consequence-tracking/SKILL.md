---
name: dialogue-choice-consequence-tracking
description: Track dialogue choices and world flags so conversations remember what the player did.
---

# Dialogue Choice Consequence Tracking

Track dialogue choices and world flags so conversations remember what the player did.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- NPCs forget major player decisions
- Choice consequences never surface
- Flag naming becomes unmaintainable

## Workflow
1. **Flag registry** — Central list of named flags with owner, type, and where set and read; no ad-hoc strings.
   Verify this step in a playable build or simulation before moving on.
2. **Choice taxonomy** — Flavor, information, relationship, and world-changing choices labeled in the editor.
   Verify this step in a playable build or simulation before moving on.
3. **Callbacks scheduled** — A choice registers a later scene, letter, or NPC line that proves it mattered.
   Verify this step in a playable build or simulation before moving on.
4. **Relationship values with thresholds** — Dialogue checks bands (hostile, neutral, trusted), not exact numbers.
   Verify this step in a playable build or simulation before moving on.
5. **Default states** — Every check has a sensible result if the player skipped optional content.
   Verify this step in a playable build or simulation before moving on.
6. **Editor validation** — Tools flag unreachable lines, unset flags, and choices with no consequence.
   Verify this step in a playable build or simulation before moving on.
7. **Save compatibility** — New flags default safely when loading old saves after updates.
   Verify this step in a playable build or simulation before moving on.
8. **Playtest memory** — Testers should be able to name a choice the game remembered.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Major choices get visible callbacks
- [ ] Flag registry prevents naming chaos
- [ ] Skipped content never breaks dialogue
- [ ] Old saves load with new flags

## Pitfalls
- Hundreds of undocumented one-off flags
- Choices marketed as important, then ignored
- NPCs greeting heroes as strangers
- Consequences only in ending slides

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
