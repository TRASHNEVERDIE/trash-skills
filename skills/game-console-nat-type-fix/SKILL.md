---
name: game-console-nat-type-fix
description: Fix strict NAT on game consoles that blocks parties, matchmaking, and voice chat.
---

# Game Console Nat Type Fix

NAT type depends on router settings and sometimes the ISP. Work from console test results outward.

## When to use

- NAT type shows strict or type 3
- Cannot join friends' parties or hear voice chat
- Matchmaking takes forever

## Workflow

1. Run the console network test and record NAT result and speeds.
2. Enable UPnP on the router or forward the console's required ports.
3. Reserve the console's IP address so forwards stay valid.
4. Check for double NAT: two routers both translating addresses.
5. If the ISP uses carrier-grade NAT, ask about a public IP option.
6. Restart modem, router, and console in that order after changes.
7. Retest NAT and join a party to confirm voice works.

## Quality checks

- NAT reports open or moderate/type 2 or better.
- Party voice and matchmaking work.
- Console address reserved for stability.

## Pitfalls

- Putting the console in DMZ as a permanent fix without understanding exposure.
- Forwarding ports to an address that changes weekly.
- Blaming the console for ISP-level NAT.

## Worked example

Example: strict NAT traced to a modem-router plus a second router; bridging one device opened NAT immediately.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
