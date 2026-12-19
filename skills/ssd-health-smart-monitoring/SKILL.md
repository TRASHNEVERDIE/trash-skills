---
name: ssd-health-smart-monitoring
description: Read SSD SMART data and endurance ratings to replace drives before they fail.
---

# SSD Health and SMART Monitoring

SSDs rarely warn loudly; SMART attributes and wear indicators tell the story if you look quarterly.

## When to use

- Drive is years old and holds the only copy
- System freezes during disk activity
- You are buying a used laptop or SSD
- Writes have been heavy from video work

## Workflow

1. **Identify the drive.**
   Note model, capacity, firmware and interface from system tools.
2. **Read SMART summary.**
   Use the maker's tool or smartctl; check overall health and critical warnings.
3. **Check wear level.**
   Percentage-used or media-wear indicators estimate remaining endurance.
4. **Watch error counters.**
   Growing media errors, reallocated or uncorrectable counts demand backup now.
5. **Compare terabytes written.**
   Set TBW against the rated endurance for the model.
6. **Verify backups first.**
   Any worrying attribute means backup before diagnostics or firmware updates.
7. **Update firmware carefully.**
   Apply maker firmware on stable power after backup.
8. **Plan replacement window.**
   Order the successor when wear or errors trend wrong, clone while healthy.

## Quality checks

- [ ] SMART status recorded with date for trending
- [ ] Backup verified before any risky step
- [ ] Wear and TBW compared with rated endurance
- [ ] Replacement planned before failure, not after

## Pitfalls

- Trusting 'health 100%' from one vague tool
- Running heavy scans on a failing drive before backup
- Ignoring critical-warning flags
- Cloning a dying drive without imaging first
