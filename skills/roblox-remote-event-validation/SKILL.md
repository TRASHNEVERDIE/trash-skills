---
name: roblox-remote-event-validation
description: Validate Roblox RemoteEvent and RemoteFunction calls on the server against abuse.
---

# Roblox Remote Event Validation

Validate Roblox RemoteEvent and RemoteFunction calls on the server against abuse.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Clients can fire remotes with fake values
- Economy or combat trusts client input
- Rate limits and sanity checks are missing

## Workflow
1. **Never trust arguments** — Server recomputes damage, price, and rewards from its own state.
   Verify this step in a playable build or simulation before moving on.
2. **Type and range checks** — Verify argument types, string lengths, and numeric ranges before use.
   Verify this step in a playable build or simulation before moving on.
3. **Ownership checks** — The requesting player must own the item, be in range, and meet level requirements.
   Verify this step in a playable build or simulation before moving on.
4. **Rate limiting per player** — Token bucket per remote; excess calls ignored and logged.
   Verify this step in a playable build or simulation before moving on.
5. **State checks** — Cooldowns, alive status, and game phase verified server-side for every action.
   Verify this step in a playable build or simulation before moving on.
6. **RemoteFunction caution** — Prefer events; functions that yield can be stalled by abusive clients.
   Verify this step in a playable build or simulation before moving on.
7. **Minimize remote surface** — Few, well-named remotes with documented payloads instead of one generic remote.
   Verify this step in a playable build or simulation before moving on.
8. **Test as an attacker in your own game** — Fire remotes with wrong types and values in Studio to verify rejection.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Fake values cannot change server state
- [ ] Spam calls are rate-limited silently
- [ ] Every action checks ownership and range
- [ ] Payloads are documented per remote

## Pitfalls
- Client sends final price or damage
- Generic remote handling all actions
- No cooldown checks on server
- Errors that kick legitimate players on lag

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
