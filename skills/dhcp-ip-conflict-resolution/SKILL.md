---
name: dhcp-ip-conflict-resolution
description: Fix duplicate IP addresses and exhausted DHCP pools that cause random disconnects.
---

# DHCP and IP Conflict Resolution

Two devices claiming one address produce maddening intermittent faults. Find the squatter, then fix the pool design.

## When to use

- Devices report an IP address conflict
- A printer or camera keeps disappearing
- New guests cannot join the network
- Static addresses were set by hand over time

## Workflow

1. **Capture the conflict.**
   Note the disputed address, MAC addresses involved and when drops occur.
2. **List current leases.**
   Open the router DHCP table and identify every device holding the address.
3. **Find manual statics.**
   Check printers, cameras and PCs for hand-set addresses inside the DHCP pool.
4. **Shrink or move the pool.**
   Reserve a range outside the pool for infrastructure, or use DHCP reservations instead.
5. **Convert statics to reservations.**
   Bind infrastructure MACs to fixed addresses in the router so one system owns allocation.
6. **Check pool size.**
   Ensure the pool exceeds peak device count including phones, TVs and IoT gear.
7. **Force renewal.**
   Restart or renew leases on conflicting devices after the redesign.
8. **Verify over a day.**
   Watch for conflicts and confirm infrastructure stays reachable at its reserved address.

## Quality checks

- [ ] No address is both pooled and manually assigned
- [ ] Infrastructure uses reservations, documented in one place
- [ ] Pool size exceeds peak device count with headroom
- [ ] A full day passes with no conflict warnings

## Pitfalls

- Setting statics inside the DHCP pool and hoping
- Giving two devices the same 'fixed' address from memory
- Enlarging the pool into the static range
- Rebooting everything without fixing allocation ownership
