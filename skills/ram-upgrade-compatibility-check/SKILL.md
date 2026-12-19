---
name: ram-upgrade-compatibility-check
description: Match RAM type, speed, voltage and slot layout before buying memory for a laptop or PC.
---

# RAM Upgrade Compatibility Check

RAM looks interchangeable and is not. Generation, form factor and rank decide whether the machine boots.

## When to use

- Machine slows with many tabs and apps
- You found cheap memory online
- Current RAM amount and slots are unknown
- Upgrade must not void a warranty

## Workflow

1. **Read current configuration.**
   Use system info or CPU-Z to list slots used, size, type and speed.
2. **Confirm generation.**
   DDR4 and DDR5 are not interchangeable; check the exact platform requirement.
3. **Check form factor.**
   Laptops take SO-DIMM, desktops DIMM; some thin laptops have soldered RAM.
4. **Find the ceiling.**
   Look up maximum supported capacity and per-slot limits for the model.
5. **Match speed and voltage.**
   Buy at or above supported speed; the system runs at the slowest stick.
6. **Prefer matched pairs.**
   Two equal sticks enable dual channel; mixing sizes may still work asymmetrically.
7. **Mind XMP/EXPO profiles.**
   Advertised speeds may need a BIOS profile the board must support.
8. **Test after install.**
   Run a memory test overnight and confirm the full capacity is recognised.

## Quality checks

- [ ] Generation, form factor and ceiling verified from model specs
- [ ] New sticks match or exceed required speed
- [ ] Full capacity recognised after install
- [ ] Memory test passes without errors

## Pitfalls

- Buying DDR5 for a DDR4 board because it was on sale
- Forgetting soldered RAM cannot be upgraded
- Mixing random sticks and blaming the OS for crashes
- Skipping the post-install memory test
