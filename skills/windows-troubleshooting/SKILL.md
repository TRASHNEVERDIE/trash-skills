---
name: windows-troubleshooting
description: Diagnose and fix common Windows problems safely, with backups before risky changes.
---

# Windows Troubleshooting

Windows issues usually trace to updates, drivers, disk space, or startup overload. Prefer built-in
tools and restore points over registry cleaners.

## When to use

- PC became slow or freezes
- Update fails or loops
- Blue screen or random restarts
- Program will not install or open
- Disk nearly full warnings

## Workflow

1. **Back up and note the change.**
   Confirm personal files are backed up; record what changed before the problem (update, driver, new app).
2. **Restart and check updates.**
   A full restart, then Windows Update including optional driver updates from the manufacturer.
3. **Check disk and health.**
   Free space below 15 percent causes slowdowns; run built-in drive health and memory diagnostics if crashes repeat.
4. **Trim startup.**
   Disable non-essential startup apps in Task Manager; keep security software enabled.
5. **Use built-in troubleshooters.**
   Run the relevant Windows troubleshooter and System File Checker before third-party tools.
6. **Isolate drivers.**
   Roll back a recently updated graphics/network driver if problems started right after it.
7. **Scan for malware.**
   Full Windows Security scan if behavior is strange, especially with pop-ups or redirects.
8. **Reset as a last resort.**
   Use 'Reset this PC' keeping files only after backup, and reinstall apps from official sources.

## Quality checks

- [ ] Backup confirmed before major changes
- [ ] Updates and drivers current from official sources
- [ ] Startup list lean and disk has breathing room
- [ ] Problem reproduced or confirmed gone after restart
- [ ] No registry-cleaner or driver-booster tools installed

## Pitfalls

- Downloading 'PC fixer' tools from pop-up ads
- Disabling antivirus to make a program install
- Deleting system folders to free space
- Ignoring repeated blue screens until the drive fails
- Resetting without a tested backup
