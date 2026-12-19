---
name: session-token-hygiene-review
description: Review active sessions and tokens across accounts and revoke stale or risky access.
---

# Session Token Hygiene Review

Review active sessions and tokens across accounts and revoke stale or risky access.

This is defensive guidance: it focuses on prevention, detection, recovery, and safer habits, and it does not cover attacking systems or other people. Adapt the details to your jurisdiction, tools, and risk level, and get qualified legal or professional advice where the stakes are high.

## When to use

- A user sees unfamiliar devices, or a team wants a quarterly access cleanup.
- You need a repeatable checklist rather than improvising under pressure.
- The people involved have mixed technical confidence and need plain language.
- You want evidence that the work was done, not just good intentions.

## Workflow

1. **List active sessions in email, cloud storage, banking, and social accounts.**
2. **Match each session to a known device, location, and last-used date.**
3. **Revoke sessions on sold, lost, or shared devices first.**
4. **Rotate API tokens and app passwords older than the agreed limit.**
5. **Shorten session lifetimes for admin consoles where configurable.**
6. **Enable alerts for new-device sign-ins.**
7. **Record what was revoked so legitimate breakage can be traced.**
8. **Repeat on a calendar tied to staff changes.**

Work through the steps in order the first time; afterwards, revisit the early inventory and review steps on a regular cadence so the protection does not quietly decay.

## Quality checks

- [ ] No unknown sessions remain on primary email.
- [ ] Old API tokens have owners and expiry dates.
- [ ] Revoked users can still sign in through approved paths.
- [ ] Alerts were tested with a deliberate new sign-in.
- [ ] A second person has spot-checked the result.
- [ ] Dates, owners, and next review are recorded.

## Pitfalls

- Revoking everything at once and locking out on-call staff.
- Ignoring third-party app authorizations that survive password changes.
- Treating approximate locations as proof of compromise.
- Leaving long-lived tokens in old CI jobs.
- Treating a one-time setup as permanent; accounts, devices, and threats change.
- Skipping documentation, which makes the next person start from zero.
