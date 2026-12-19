---
name: dual-boot-partition-planning
description: Plan disk partitions, bootloaders and shared data for a safe Windows and Linux dual boot.
---

# Dual-Boot Partition Planning

Dual boot succeeds on planning: space, firmware mode, backups and a shared data strategy decided before installers run.

## When to use

- You want Linux beside Windows
- One disk must hold both systems
- Files need sharing between systems
- Secure boot and encryption are in play

## Workflow

1. **Back up everything.**
   Image or copy irreplaceable data; partitioning mistakes are unforgiving.
2. **Check firmware mode.**
   Install both systems in UEFI mode for predictable boot entries.
3. **Shrink from within Windows.**
   Use Windows disk tools to shrink its partition, leaving unallocated space.
4. **Size Linux sensibly.**
   Allocate root, home if separate, and swap or swapfile per distribution guidance.
5. **Plan shared data.**
   A separate NTFS or exFAT partition avoids writing to the Windows system volume.
6. **Mind BitLocker.**
   Suspend or note recovery keys before firmware and partition changes.
7. **Install Linux second.**
   Let its bootloader detect Windows; verify both entries boot.
8. **Test updates on both.**
   Run each system's updates and confirm the boot menu survives.

## Quality checks

- [ ] Both systems boot from the firmware menu
- [ ] Shared data lives outside system partitions
- [ ] Recovery keys and backups are stored safely
- [ ] Updates on either side keep booting intact

## Pitfalls

- Partitioning without a backup
- Mixing legacy and UEFI installs
- Writing to a hibernated Windows partition
- Shrinking Windows from the Linux installer blindly
