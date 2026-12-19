---
name: roblox-inventory-system
description: Design inventory, hotbar, and item data for your own Roblox game with server-side ownership.
---

# Roblox Inventory System

## When to use

- Players collect tools, weapons, pets, or materials.
- The hotbar is cluttered or unusable on mobile.
- Item duplication or loss bugs are appearing.
- You are planning trading, crafting, or equipment slots.

## Data first

- Every item type has an id, name, icon, rarity, stackable flag, and stats.
- Player inventory stores ids and counts or unique instances, not full definitions.
- Unique items need instance ids; stackable items need counts.
- Definitions live in a shared ModuleScript; ownership lives on the server.

## Workflow

1. List item categories: tools, consumables, materials, cosmetics, quest items.
2. Decide stack rules, max stack, and total inventory capacity.
3. Build the item definition table with icons and descriptions.
4. Store player inventory in saved data with a version field.
5. Create server functions: add, remove, equip, use, each validating ownership.
6. Send inventory changes to the client as small updates, not full resends every time.
7. Design the UI grid with search or category tabs if items exceed one screen.
8. Build a hotbar of four to six slots, reachable by touch, keys, and gamepad.
9. Show count, cooldown, and rarity color consistently everywhere.
10. Handle full inventory gracefully: message, ground drop, or overflow mail.
11. For tools, clone from server storage on equip; never trust client tool copies.
12. Add sorting by rarity, name, or recent, and remember the player's choice.
13. Test edge cases: using the last item, dying while equipped, trading mid-equip.
14. Log add and remove operations during development to trace duplication.
15. Playtest on a small phone screen with thumbs, not just a mouse.

## Economy safety

- Every grant and removal goes through one server module.
- Trades swap atomically: both sides validated before either changes.
- Quest items should be unsellable and undroppable unless designed otherwise.
- Admin grants should be logged like any other grant.

## Quality checks

- [ ] Client cannot create, duplicate, or delete items.
- [ ] Inventory saves and loads exactly, including equipped state.
- [ ] Hotbar works on touch, keyboard, and gamepad.
- [ ] Full-inventory behavior is clear to players.
- [ ] Icons and names are original or licensed.

## Pitfalls

- Storing item definitions inside every player's save data.
- Trusting the client's equipped tool for damage or effects.
- Unlimited stacks that break economy balance later.
- UI that needs precise mouse dragging on a phone.
- Adding trading before duplication bugs are understood.
