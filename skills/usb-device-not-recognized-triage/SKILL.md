---
name: usb-device-not-recognized-triage
description: Triage USB devices that are not recognized, separating cable, port, power, and driver causes.
---

# Usb Device Not Recognized Triage

Not recognized can mean no power, a charge-only cable, a dead port, or a missing driver. Test in that order.

## When to use

- Drive or phone does not appear when plugged in
- Device works on one computer but not another
- Intermittent disconnects when the cable moves

## Workflow

1. Try a different port directly on the computer, avoiding unpowered hubs.
2. Swap the cable; many bundled cables carry power only, no data.
3. Test the device on a second computer to split device versus host faults.
4. Check device manager or system report for an unknown device entry.
5. For drives, listen and feel for spin-up; clicking suggests hardware failure.
6. Clean lint from phone ports gently with a wooden toothpick, power off.
7. Install drivers only from the device maker if the OS lacks them.

## Quality checks

- Fault isolated to cable, port, device, or driver with evidence.
- Device mounts reliably across three reconnections.
- Data backed up first if the device is failing.

## Pitfalls

- Formatting a drive that simply was not mounting.
- Forcing connectors or using metal tools in ports.
- Trusting a clicking drive with the only copy of files.

## Worked example

Example: a phone that would not transfer files was using a charge-only cable; a data cable fixed it instantly.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
