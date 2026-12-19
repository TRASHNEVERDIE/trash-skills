---
name: dhcp-address-conflict-resolution
description: Find and fix IP address conflicts caused by duplicate static addresses and overlapping DHCP pools.
---

# Dhcp Address Conflict Resolution

Two devices with one address cause random disconnects that look like WiFi failure but follow the address, not the room.

## When to use

- A device works, then drops when another device wakes up
- Warnings about an IP address conflict appear on screen
- A new printer or camera broke an existing device

## Workflow

1. Note the conflicting address and find both devices in the router client list by MAC address.
2. Check which device has a manually set static IP inside the DHCP pool range.
3. Move static devices outside the pool or convert them to DHCP reservations.
4. Shrink or shift the DHCP pool so it never overlaps reservations.
5. Restart the affected devices so they request fresh leases.
6. Ping the address and check the ARP table to confirm only one MAC answers.
7. Record reservations in a simple list: device, MAC, address, purpose.

## Quality checks

- Only one device answers at the disputed address.
- Both devices stay online through a router reboot.
- Reservation list updated and saved.

## Pitfalls

- Setting static IPs on devices without telling the router.
- Giving every gadget a static address instead of reservations.
- Ignoring a second router or extender handing out its own addresses.

## Worked example

Example: a camera statically set to .50 collided with a laptop lease; moving the camera to a reservation at .210 ended daily dropouts.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
