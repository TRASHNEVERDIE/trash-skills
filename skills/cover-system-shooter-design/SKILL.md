---
name: cover-system-shooter-design
description: Design cover mechanics for shooters: snapping, leaning, vaulting, and enemy cover behavior.
---

# Cover System Shooter Design

Design cover mechanics for shooters: snapping, leaning, vaulting, and enemy cover behavior.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Cover feels sticky; players attach to wrong walls.
- Enemies stand in the open or never leave cover.
- Cover heights and animations mismatch level geometry.

## Inputs to gather

- Perspective: first or third person
- Cover types: low, high, destructible
- Movement verbs: vault, slide, lean, blind fire

## Workflow

1. **Standardize cover heights.** Level kit uses defined low/high cover dimensions matching animations.
2. **Make attach intentional.** Button-press attach with clear detach; avoid auto-snap while sprinting past walls.
3. **Support lean and peek.** Aim from cover exposes minimal body; camera offsets prevent wall blocking view.
4. **Design enemy cover AI.** Enemies seek cover, peek to fire, and relocate when flanked or grenaded.
5. **Add flanking pressure.** Grenades, rushers, and destructible cover prevent static stalemates.
6. **Handle transitions.** Cover-to-cover movement and vaulting over low cover without getting stuck.
7. **Test every cover piece.** Automated or manual pass: attach, aim, vault, detach at each kit piece.

## Quality checks

- [ ] Players attach to intended cover every time.
- [ ] Enemies use cover believably and can be flanked.
- [ ] No camera clipping while aiming from cover.
- [ ] Stalemates break through designed pressure tools.

## Pitfalls

- Auto-cover grabbing players mid-sprint.
- Cover pieces at random heights breaking animations.
- Enemies with perfect accuracy while player cover is weak.
- Destructible cover vanishing under the player with no warning.

**Deliverable:** A cover kit standard with attach/lean/vault rules and AI behavior notes.
