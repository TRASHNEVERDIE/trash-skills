---
name: zero-trust-access-basics
description: Apply zero-trust principles to a small network without buying a platform first.
---

# Zero Trust Access Basics

Apply zero-trust principles to a small network without buying a platform first.

This is defensive guidance: it focuses on prevention, detection, recovery, and safer habits, and it does not cover attacking systems or other people. Adapt the details to your jurisdiction, tools, and risk level, and get qualified legal or professional advice where the stakes are high.

## When to use

- Remote access relies on a flat VPN that trusts every connected device.
- You need a repeatable checklist rather than improvising under pressure.
- The people involved have mixed technical confidence and need plain language.
- You want evidence that the work was done, not just good intentions.

## Workflow

1. **Inventory users, devices, and applications that need access.**
2. **Require strong identity verification for every application, not just network entry.**
3. **Grant per-application access instead of broad network reach where possible.**
4. **Check device health signals such as encryption and OS version.**
5. **Segment servers so a compromised laptop cannot reach everything.**
6. **Log access decisions and review anomalies.**
7. **Start with the most sensitive application as a pilot.**
8. **Retire legacy VPN access in stages with user support ready.**

Work through the steps in order the first time; afterwards, revisit the early inventory and review steps on a regular cadence so the protection does not quietly decay.

## Quality checks

- [ ] Sensitive apps require MFA and managed devices.
- [ ] Network segments block lateral movement in tests.
- [ ] Access logs show who reached what.
- [ ] Pilot users work without broad VPN.
- [ ] A second person has spot-checked the result.
- [ ] Dates, owners, and next review are recorded.

## Pitfalls

- Buying tools before knowing assets and identities.
- Calling MFA alone zero trust.
- Exempting executives or IT from device checks.
- Breaking legacy apps with no fallback plan.
- Treating a one-time setup as permanent; accounts, devices, and threats change.
- Skipping documentation, which makes the next person start from zero.
