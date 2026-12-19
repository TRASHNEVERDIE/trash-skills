---
name: windows-blue-screen-minidump-reading
description: Read blue-screen stop codes and minidumps to find the faulty driver or hardware.
---

# Windows Blue Screen Minidump Reading

A blue screen names its suspects. The stop code plus the crashing module usually beats reinstalling Windows.

## When to use

- Blue screens repeat with the same code
- Crashes began after a driver update
- PC restarts too fast to read the error
- Crashes happen under gaming load

## Workflow

1. **Capture the stop code.**
   Photograph the screen or find the code in Reliability Monitor history.
2. **Check recent changes.**
   List drivers, updates and hardware added just before crashes began.
3. **Open the minidump.**
   Use WinDbg or a dump viewer; note the faulting module name.
4. **Search the module.**
   Identify which vendor driver the module belongs to before acting.
5. **Roll back or update that driver.**
   Use the maker's current or previous stable version, one change at a time.
6. **Test memory and disk.**
   Run Windows Memory Diagnostic and check drive health if codes vary wildly.
7. **Watch thermals under load.**
   Load-only crashes suggest heat or power delivery; log temperatures.
8. **Confirm stability window.**
   Use the machine normally for several days, including the original trigger.

## Quality checks

- [ ] Stop code and faulting module identified
- [ ] Fix targets the named driver or hardware
- [ ] Stability proven under the original trigger
- [ ] No shotgun reinstall was needed

## Pitfalls

- Reinstalling Windows before reading the dump
- Updating every driver at once
- Ignoring varying codes that suggest RAM faults
- Trusting registry-cleaner 'BSOD fixers'
