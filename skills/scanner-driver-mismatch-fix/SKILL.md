---
name: scanner-driver-mismatch-fix
description: Fix scanners that print fine but fail to scan due to driver or protocol mismatches.
---

# Scanner Driver Mismatch Fix

Print and scan use different drivers and protocols. A working printer proves almost nothing about scanning.

## When to use

- Printer works, scanner not found
- Scan app sees the device but fails mid-scan
- Scanning broke after an OS upgrade

## Workflow

1. Test scanning from the device panel to a USB stick if supported.
2. Confirm the computer and scanner share the same network and subnet.
3. Install the full manufacturer package, not only the print driver.
4. Try the OS built-in scan app to separate driver faults from app faults.
5. Check firewall prompts that may have blocked the scan service.
6. For older scanners, check whether the vendor still supports the current OS.
7. Record the working driver version for the next computer setup.

## Quality checks

- A full-page scan completes at the needed resolution.
- Scan destination folder or email flow works end to end.
- Driver version and source documented.

## Pitfalls

- Installing drivers from random driver-download sites.
- Assuming AirPrint or Mopria support includes scanning.
- Blaming the network when only the scan protocol is blocked.

## Worked example

Example: printing worked via the OS driver, but scanning needed the vendor package; installing it restored the scan button flow.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
