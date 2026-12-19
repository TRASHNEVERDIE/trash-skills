---
name: network-troubleshooting
description: Diagnose home or small-office network problems methodically from the wall socket outward.
---

# Network Troubleshooting

Most 'internet is down' reports are one cable, one device, or one setting. Isolate layer by layer
instead of rebooting everything at random.

## When to use

- Internet works on some devices but not others
- Wi-Fi connected but no internet access
- Speed far below the plan being paid for
- Connection drops at certain times of day
- New device cannot join the network

## Workflow

1. **Define the scope.**
   One device or all? Wi-Fi only or wired too? When did it start and what changed?
2. **Check the physical layer.**
   Power, cables seated, modem/router lights, and whether the ISP reports an outage in the area.
3. **Restart in order.**
   Modem first, wait for sync, then router, then the device; note whether the fix lasts minutes or days.
4. **Test wired vs wireless.**
   Plug a laptop into the router; if wired is fast, the problem is Wi-Fi placement, channel, or interference.
5. **Verify addressing.**
   Confirm the device got a valid IP, gateway, and DNS; forget and rejoin the network if settings look stale.
6. **Measure speed properly.**
   Test wired, close to the router, at different times; compare with the plan before blaming the ISP.
7. **Check for hogs and faults.**
   Cloud backups, updates, a failing switch port, or a device flooding the network.
8. **Escalate with evidence.**
   Give the ISP timestamps, light states, wired test results, and what was already tried.

## Quality checks

- [ ] Scope identified: device, Wi-Fi, router, or ISP
- [ ] Wired test result recorded
- [ ] Speed measured against the paid plan
- [ ] Fix verified over hours, not minutes
- [ ] Notes kept so the next incident starts faster

## Pitfalls

- Rebooting everything repeatedly without noting results
- Testing speed over weak Wi-Fi and blaming the ISP
- Changing DNS, MTU, and channels all at once
- Factory-resetting the router as a first step
- Ignoring a damaged cable because 'it worked yesterday'
