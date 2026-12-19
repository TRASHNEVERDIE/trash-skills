---
name: construct-event-sheet-architecture
description: Organize Construct event sheets with includes, groups, functions, and naming so large projects stay maintainable.
---

# Construct Event Sheet Architecture

Organize Construct event sheets with includes, groups, functions, and naming so large projects stay maintainable.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- One event sheet holds thousands of events and nobody can find anything.
- Copy-pasted logic diverges between layouts.
- Performance suffers from every-frame events everywhere.

## Inputs to gather

- Game systems list: player, enemies, UI, audio, saves
- Layouts and shared vs. layout-specific logic
- Team size and naming conventions

## Workflow

1. **Split sheets by system.** Player, Enemies, UI, Audio sheets included where needed; layouts keep only layout logic.
2. **Use functions with parameters.** Repeated actions become functions; return values instead of global temp variables.
3. **Group and comment.** Groups per feature with comments explaining why, not what.
4. **Name objects and variables clearly.** Families and instance variables follow a written convention.
5. **Replace every-tick checks.** Use triggers, timers, and 'on created/destroyed' instead of polling conditions.
6. **Centralize input.** One input sheet maps keys/touch to action variables other systems read.
7. **Profile event cost.** Use debugger CPU measures to find sheets eating frame time.

## Quality checks

- [ ] A new feature touches one sheet, not five layouts.
- [ ] No duplicated logic blocks maintained in parallel.
- [ ] Every-tick events are justified and few.
- [ ] Debugger shows no sheet dominating CPU unexpectedly.

## Pitfalls

- Global variables as an untyped message bus between everything.
- Event sheets named Sheet1, Sheet2 forever.
- Copying a layout to make a level, forking its logic.
- Functions with ten parameters instead of object data.

**Deliverable:** A sheet map, naming convention, and function library for the project.
