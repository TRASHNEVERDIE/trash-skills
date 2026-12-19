---
name: bluetooth-pairing-loop-fix
description: Break Bluetooth pairing loops where a device connects, drops, and asks to pair again.
---

# Bluetooth Pairing Loop Fix

Pairing loops usually mean stale pairing records on one side. Clearing both sides cleanly beats repeated attempts.

## When to use

- Headphones pair then disconnect within seconds
- Device appears twice in the Bluetooth list
- Pairing code prompt repeats endlessly

## Workflow

1. Forget the device on the phone or computer completely.
2. Reset pairing mode on the accessory using its manual's button sequence.
3. Check whether the accessory is still connected to another nearby device.
4. Move away from crowded 2.4 GHz sources and retry within one metre.
5. Update accessory firmware if the maker provides an app.
6. On computers, remove stale Bluetooth entries and restart the Bluetooth service.
7. Pair once, then test reconnection by powering the accessory off and on.

## Quality checks

- Device reconnects automatically after power cycle.
- Only one entry for the device exists.
- Audio or input stable for a full session.

## Pitfalls

- Pairing repeatedly without forgetting the old record.
- Testing beside a microwave or crowded router shelf.
- Ignoring that the accessory is happily connected to a tablet in another room.

## Worked example

Example: earbuds looping on a laptop were still bonded to a tablet; disconnecting there and re-pairing fixed the loop.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
