---
name: visual-novel-choice-flag-tracking
description: Track visual novel choices with flags and variables so branches remember what the player did.
---

# Visual Novel Choice Flag Tracking

Branching stories collapse under untracked state. A flag discipline keeps endings reachable and dialogue consistent.

## When to use

- Endings trigger incorrectly or never trigger
- Characters forget earlier choices in dialogue
- Branch count explodes beyond what writers can maintain

## Workflow

1. **Name flags by meaning**
   met_rival, promised_help, lied_about_letter; never flag_37 that nobody remembers.

2. **Separate flags from stats**
   Boolean story flags for events, numeric affection or morality for gradual change.

3. **Gate scenes explicitly**
   Each scene lists required and forbidden flags at the top of its script file.

4. **Fold branches back**
   Choices change scenes and lines, then rejoin the main trunk; full divergence only near endings.

5. **Build a flag audit tool**
   Script scans for flags set but never read, read but never set, and unreachable scenes.

6. **Playtest ending matrix**
   Automated or checklist runs covering each ending and major flag combination.

## Quality checks

- Every ending is reachable through documented choices
- Dialogue references earlier decisions accurately
- No flag is read before any path sets it
- Writers can add a scene without breaking existing branches

## Pitfalls

- Choices that change nothing but pretend to matter
- Affection numbers visible enough to game every line
- Branches that never rejoin, doubling writing each chapter
- Flags set in optional scenes that main plot requires
