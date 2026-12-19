---
name: esim-activation-failure-help
description: Work through eSIM QR, carrier-lock and provisioning failures without losing the profile.
---

# eSIM Activation Failure Help

eSIM faults split into scanning, provisioning and lock problems. Identify the stage before deleting anything.

## When to use

- QR code scans but activation stalls
- eSIM shows no service after transfer
- New phone cannot download the profile
- Carrier app transfer fails midway

## Workflow

1. **Identify the stage.**
   Note whether failure is at scan, download, activation or first network registration.
2. **Check lock and compatibility.**
   Confirm the phone is unlocked, supports the carrier's bands and eSIM on that model variant.
3. **Use stable Wi-Fi.**
   Profile download needs internet; stay on Wi-Fi with VPN off during activation.
4. **Mind single-use codes.**
   Many QR codes work once; ask the carrier to reissue instead of rescanning a spent code.
5. **Enter details manually.**
   If scanning fails, type the SM-DP+ address and activation code exactly from the carrier.
6. **Restart and wait.**
   Restart, then allow provisioning time before toggling the line repeatedly.
7. **Avoid deleting first.**
   Deleting a half-provisioned profile can strand the number; contact carrier before removal.
8. **Test voice, SMS, data.**
   Verify all three, plus emergency calling info and the displayed number.

## Quality checks

- [ ] Line registers and passes voice, SMS and data tests
- [ ] Old SIM behaviour is understood before disposal
- [ ] Carrier confirms the number moved to the eSIM
- [ ] No spent QR code was retried into a lockout

## Pitfalls

- Deleting the eSIM to 'start over' without carrier advice
- Scanning a one-time QR on the wrong phone
- Activating over a VPN or flaky connection
- Assuming every regional model supports eSIM
