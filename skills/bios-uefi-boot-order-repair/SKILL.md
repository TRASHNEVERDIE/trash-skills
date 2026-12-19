---
name: bios-uefi-boot-order-repair
description: Restore correct boot order and UEFI settings when a PC boots to the wrong drive or setup screen.
---

# BIOS UEFI Boot Order Repair

Boot failures after updates or drive swaps are usually order, mode or a dead CMOS battery, not a dead disk.

## When to use

- PC boots into BIOS every start
- Wrong drive or old OS loads
- New SSD is not offered as boot option
- Settings reset after power loss

## Workflow

1. **Note current settings.**
   Photograph boot order, mode and secure-boot state before changing anything.
2. **Check drive detection.**
   Confirm the intended drive appears in storage list; reseat cables if absent.
3. **Set Windows Boot Manager first.**
   UEFI installs boot via the manager entry, not the raw drive name.
4. **Match boot mode.**
   UEFI versus legacy/CSM must match how the OS was installed.
5. **Review secure boot.**
   Leave enabled unless a specific OS requires otherwise; note any key warnings.
6. **Replace CMOS battery.**
   Settings lost on unplug point to a flat CR2032 in older machines.
7. **Save and cold-boot test.**
   Save, shut down fully, unplug briefly, then boot to prove settings persist.
8. **Document final state.**
   Record working settings for the next drive change.

## Quality checks

- [ ] Cold boot reaches the intended OS directly
- [ ] Boot mode matches the installed OS
- [ ] Settings survive a full power disconnect
- [ ] Final configuration documented

## Pitfalls

- Randomly toggling secure boot and CSM together
- Formatting a drive the BIOS simply did not list first
- Ignoring a dead CMOS battery
- Changing five settings without notes
