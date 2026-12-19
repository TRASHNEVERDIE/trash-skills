---
name: home-network-security-audit
description: Audit a home network for exposed services, weak settings, and forgotten devices.
---

# Home Network Security Audit

Home networks accumulate smart TVs, cameras, and old routers. An audit finds what is actually connected and exposed.

## When to use

- New router or new home setup
- Unknown devices in the client list
- Camera or NAS reachable from the internet unexpectedly

## Workflow

1. List every connected device and identify each by name or MAC.
2. Change default admin passwords on router, cameras, and NAS.
3. Disable remote administration and UPnP unless genuinely needed.
4. Check port forwarding rules and remove forgotten ones.
5. Update firmware on router and connected gadgets.
6. Put IoT devices on a guest or separate network where supported.
7. Enable automatic updates and WPA3 or WPA2 with a strong passphrase.

## Quality checks

- Every device identified or removed.
- No default passwords or stale port forwards remain.
- Firmware current on network-facing devices.

## Pitfalls

- Port-forwarding cameras instead of using their secure app relay.
- Leaving WPS enabled for convenience.
- Auditing once and never after adding new gadgets.

## Worked example

Example: an audit found a forgotten port forward to an old camera; removing it and isolating IoT devices closed the exposure.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
