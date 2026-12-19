---
name: mobile-data-apn-repair
description: Restore mobile data after SIM swaps or updates by correcting APN settings safely.
---

# Mobile Data APN Repair

A wrong APN leaves full signal with no data. Record originals, use carrier-published values, change one profile at a time.

## When to use

- Signal bars are full but mobile data never connects
- Data broke after a SIM or phone change
- MMS or hotspot fails while browsing works
- Roaming data will not start

## Workflow

1. **Rule out basics.**
   Toggle airplane mode, confirm data is enabled and the correct SIM is chosen for data.
2. **Check account state.**
   Verify plan balance, data quota and that the carrier has no outage or barring.
3. **Screenshot current APN.**
   Save every field before editing so you can revert.
4. **Get carrier values.**
   Use the carrier's official APN page or automatic configuration message, not random forums.
5. **Create a fresh profile.**
   Add a new APN rather than overwriting, select it, and restart the phone.
6. **Test each service.**
   Browse, send MMS and start hotspot separately; they may use different APNs.
7. **Reset network settings last.**
   Use full network reset only after noting Wi-Fi passwords and Bluetooth pairings it will erase.
8. **Confirm roaming fields.**
   Abroad, enable data roaming and check the visited network selection is automatic.

## Quality checks

- [ ] Data connects after restart and survives airplane toggle
- [ ] Original APN values are saved for rollback
- [ ] MMS and hotspot tested, not just browsing
- [ ] No unofficial APN promising free data was used

## Pitfalls

- Copying APNs from 'free internet' tricks
- Resetting network settings as the first step
- Editing fields without recording originals
- Forgetting dual-SIM data selection
