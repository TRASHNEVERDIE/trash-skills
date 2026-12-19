---
name: vpn-split-tunnel-troubleshooting
description: Repair split-tunnel VPNs where local printers, LAN devices or selected sites stop working.
---

# VPN Split-Tunnel Troubleshooting

Split tunnelling routes some traffic through the tunnel and some directly; most faults are routing or DNS mismatches.

## When to use

- Local printer vanishes when VPN connects
- Work sites load but home devices do not
- Only some domains fail through the tunnel
- Speed collapses for non-work traffic

## Workflow

1. **Define intended routes.**
   List what must go through the VPN and what should stay local before changing settings.
2. **Inspect the route table.**
   Compare routes with VPN on and off; look for a default route hijacking local subnets.
3. **Check subnet collisions.**
   If home and office both use 192.168.1.0/24, expect confusion; change the home range if allowed.
4. **Test DNS per path.**
   Confirm internal names resolve via VPN DNS and public names still resolve locally.
5. **Allow local network access.**
   Enable the client's local-LAN option if policy permits it.
6. **Verify printer by IP.**
   Print to the printer's IP to separate discovery failure from routing failure.
7. **Check MTU symptoms.**
   Large transfers stalling suggests MTU; test smaller packet sizes with IT guidance.
8. **Escalate with evidence.**
   Send IT route tables, timestamps and failing destinations rather than 'VPN broken'.

## Quality checks

- [ ] Local and tunnel destinations both reachable as intended
- [ ] No subnet collision between home and office
- [ ] DNS answers match the path each name should take
- [ ] Changes comply with employer VPN policy

## Pitfalls

- Disabling security controls to make printing work
- Routing everything through a slow tunnel unnecessarily
- Ignoring identical home/office subnets
- Testing discovery only and missing raw IP reachability
