---
name: credential-stuffing-defense-basics
description: Defend accounts and login pages against automated reuse of leaked passwords.
---

# Credential Stuffing Defense Basics

Defend accounts and login pages against automated reuse of leaked passwords.

This is defensive guidance: it focuses on prevention, detection, recovery, and safer habits, and it does not cover attacking systems or other people. Adapt the details to your jurisdiction, tools, and risk level, and get qualified legal or professional advice where the stakes are high.

## When to use

- Login attempts spike or users reuse passwords across services.
- You need a repeatable checklist rather than improvising under pressure.
- The people involved have mixed technical confidence and need plain language.
- You want evidence that the work was done, not just good intentions.

## Workflow

1. **Require unique passwords via a password manager for staff and encourage it for customers.**
2. **Enforce MFA or passkeys on internet-facing logins.**
3. **Rate-limit and progressively delay repeated failed logins.**
4. **Screen new passwords against known-breached password lists.**
5. **Alert on impossible travel and many accounts tried from one source.**
6. **Force resets only for accounts showing successful suspicious logins.**
7. **Publish guidance telling users how to check and fix reuse.**
8. **Measure attack volume so controls can be tuned, not guessed.**

Work through the steps in order the first time; afterwards, revisit the early inventory and review steps on a regular cadence so the protection does not quietly decay.

## Quality checks

- [ ] MFA covers all admin and remote access.
- [ ] Breached-password screening is active at signup and reset.
- [ ] Lockout policy does not enable easy denial of service against named users.
- [ ] Alerts reach someone who can act.
- [ ] A second person has spot-checked the result.
- [ ] Dates, owners, and next review are recorded.

## Pitfalls

- Relying on password complexity rules instead of uniqueness.
- Blocking whole countries that include real customers.
- Captcha on every login harming accessibility.
- Ignoring successful logins during an attack wave.
- Treating a one-time setup as permanent; accounts, devices, and threats change.
- Skipping documentation, which makes the next person start from zero.
