---
name: android-safe-mode-isolation
description: Use safe mode to prove whether a third-party app causes crashes, ads or battery drain.
---

# Android Safe Mode Isolation

Safe mode disables downloaded apps, turning guesswork into a binary test: fault present or gone.

## When to use

- Ads pop up over other apps
- Phone overheats since installing something
- Crashes started after an update spree
- Battery drain has no obvious owner

## Workflow

1. **Record symptoms first.**
   Note frequency and triggers so the safe-mode comparison is meaningful.
2. **Enter safe mode.**
   Long-press power, then long-press Power off and confirm; exact steps vary by maker.
3. **Use the phone normally.**
   Reproduce the trigger: calls, camera, browsing, idle time.
4. **Interpret the result.**
   Symptoms gone means a downloaded app; symptoms present points to system or hardware.
5. **Exit and uninstall in batches.**
   Remove most recent or most suspicious apps first, testing between batches.
6. **Check device-admin apps.**
   Some stubborn apps need admin rights revoked before uninstall.
7. **Review accessibility services.**
   Overlay ads often ride accessibility access; disable unknown services.
8. **Restart clean.**
   Reboot normally and monitor a full day before declaring victory.

## Quality checks

- [ ] Safe-mode result clearly separates app vs system cause
- [ ] Removed apps are listed so nothing essential is lost
- [ ] Accessibility and admin grants audited
- [ ] A full day passes without symptoms

## Pitfalls

- Factory resetting before the safe-mode test
- Uninstalling everything at once and learning nothing
- Forgetting admin-protected adware
- Declaring success after five quiet minutes
