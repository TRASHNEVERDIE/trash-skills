---
name: ethernet-cable-fault-isolation
description: Isolate bad cables, ports and negotiation faults when a wired link drops or falls to 100 Mbps.
---

# Ethernet Cable Fault Isolation

Wired faults are usually physical: a damaged pair, loose punch-down or kinked patch lead. Swap one element at a time.

## When to use

- Link negotiates 100 Mbps instead of gigabit
- Connection drops when the cable is touched
- One wall socket works and another does not
- Packet loss appears only on one device

## Workflow

1. **Record negotiated speed.**
   Check link speed on both ends and note whether it flaps in logs or lights.
2. **Inspect ends first.**
   Look for bent pins, cracked plugs, loose boots and cables crushed by furniture.
3. **Swap the patch lead.**
   Replace with a known-good factory cable; retest speed and stability.
4. **Swap the switch port.**
   Move to another port to separate cable faults from port faults.
5. **Test the wall run.**
   Use a cable tester for continuity, shorts and split pairs on installed cabling.
6. **Check pair order.**
   Verify both ends use the same T568A or T568B scheme; gigabit needs all four pairs.
7. **Reseat and re-terminate.**
   Re-punch keystones with fresh untwisted length kept as short as possible.
8. **Stress test.**
   Run a large local file transfer and watch for drops, errors or renegotiation.

## Quality checks

- [ ] Link holds gigabit through a sustained transfer
- [ ] Fault follows a specific cable or port when swapped
- [ ] Both ends share one wiring scheme
- [ ] No crushed or sharply kinked sections remain

## Pitfalls

- Replacing the switch before testing a two-dollar patch lead
- Untwisting pairs for centimetres at the jack
- Assuming Cat6 printed on a cable guarantees quality
- Forcing speed settings to mask a physical fault
