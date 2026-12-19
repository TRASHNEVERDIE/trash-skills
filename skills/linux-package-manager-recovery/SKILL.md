---
name: linux-package-manager-recovery
description: Recover apt or dnf from broken dependencies, held packages and interrupted upgrades.
---

# Linux Package Manager Recovery

Package managers fail loudly and recover well if you read errors instead of forcing. Back up configs, then repair stepwise.

## When to use

- apt reports unmet dependencies
- Upgrade was interrupted by power loss
- Held packages block security updates
- Third-party repository broke the system

## Workflow

1. **Read the actual error.**
   Run the update again and capture the first real error, not the cascade after it.
2. **Finish interrupted configuration.**
   Run the configure-pending step the tool suggests before anything else.
3. **Fix broken dependencies.**
   Use the manager's fix-broken option and review what it proposes to remove.
4. **Audit third-party repos.**
   Disable suspect PPAs or repos, refresh, and see whether errors clear.
5. **Check held packages.**
   List holds and learn why each was held before releasing it.
6. **Free disk space.**
   Full /boot or root partitions stall kernel and package installs.
7. **Upgrade in stages.**
   Apply security updates first, reboot if kernel changed, then the rest.
8. **Snapshot next time.**
   Enable filesystem snapshots or backups before major upgrades.

## Quality checks

- [ ] Package operations complete without errors
- [ ] No essential package was removed to force success
- [ ] Third-party repos are inventoried and intentional
- [ ] Disk space headroom restored

## Pitfalls

- Forcing installs with ignore-dependency flags
- Deleting lock files while the manager still runs
- Removing half the desktop to satisfy one package
- Adding random repositories for one app
