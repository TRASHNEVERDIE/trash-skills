---
name: roblox-luau-unit-testing-mocks
description: Unit test Luau game logic with mocks for DataStores, players, and time.
---

# Roblox Luau Unit Testing Mocks

Economy and combat math deserve tests that run without a live server.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Refactoring core logic feels risky
- Balance formulas change often
- Bugs reach players that tests would catch
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Separate logic from Instances.** Pure functions take tables and return tables; thin wrappers touch the game.
   Test it with two Studio players so replication gaps show up immediately.
2. **Mock external services.** Fake DataStore, clock, and random with deterministic behavior.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Test edge cases first.** Zero, negative, max-stack, empty inventory, exact-boundary values.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Run tests in Studio or CI.** A test place or Rojo plus runner executes suites on every change.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Assert invariants.** Currency never negative, stacks never exceed max, totals reconcile.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Keep tests fast and named.** Test names describe behavior so failures read like bug reports.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Core math suites run in seconds.
- Refactors that break invariants fail tests before publishing.
- Mocks make time and randomness deterministic.
- Edge cases have explicit coverage.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Testing only happy paths.
- Tests that require live players or real DataStores.
- Mocking so much the test verifies the mock.
- No tests around currency or inventory mutation.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.
