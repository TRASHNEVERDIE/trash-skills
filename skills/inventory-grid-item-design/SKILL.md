---
name: inventory-grid-item-design
description: Design grid and slot inventories with item shapes, stacking, sorting, and controller-friendly navigation.
---

# Inventory Grid Item Design

Design grid and slot inventories with item shapes, stacking, sorting, and controller-friendly navigation.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Inventory UI is a chore: tiny slots, no sorting, lost items.
- Item shapes and stacking rules were never decided.
- Controller and mouse navigation conflict.

## Inputs to gather

- Item categories, sizes, and stack limits
- Carry limits: weight, slots, or both
- Input methods: mouse, controller, touch

## Workflow

1. **Choose the model.** Slot list, grid with shapes, or weight-based — pick based on item variety and session length.
2. **Define stacking rules.** Consumables stack, gear does not; max stack sizes per category.
3. **Design sorting and filters.** Sort by type/value/recent; filters for weapons, consumables, quest items.
4. **Protect quest items.** Quest items cannot be dropped/sold; marked clearly.
5. **Make navigation spatial.** Controller focus moves predictably; drag-and-drop has a button alternative.
6. **Show comparisons.** Equipping shows stat deltas against current gear without menu diving.
7. **Handle overflow gracefully.** Full inventory prompts swap/drop instead of silently losing loot.

## Quality checks

- [ ] Players find a healing item in under three seconds mid-danger.
- [ ] No item can be lost through UI edge cases.
- [ ] Sorting is stable and reversible.
- [ ] Inventory works fully with controller alone.

## Pitfalls

- Grid shapes that punish every non-rectangular item.
- Stack limits so low the grid fills with potions.
- Tooltips hiding the stat that matters most.
- Drop confirmation dialogs for worthless junk.

**Deliverable:** An inventory model spec with stacking, sorting, and navigation rules.
