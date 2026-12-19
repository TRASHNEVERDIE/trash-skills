---
name: testing-basics
description: Write unit tests and regression checks that catch bugs before users do.
---

# Testing Basics

Tests are executable checklists. A handful of focused tests around money, dates, and
core logic prevents bugs that embarrass you in front of users.

## When to use

- Adding tests to a script, bot, or small app
- Fixing a bug so it never returns
- Refactoring code without fear
- Checking edge cases you keep forgetting

## Workflow

1. **Test behaviour, not internals.**
   Assert outputs for given inputs; avoid locking in implementation details.
2. **Start with the riskiest logic.**
   Calculations, parsing, permissions, anything touching money or data loss.
3. **Use arrange-act-assert.**
   Set up data, run the function, check the result; one idea per test.
4. **Cover edge cases.**
   Empty, zero, maximum, duplicate, and invalid inputs alongside happy paths.
5. **Write a failing test for each bug.**
   Reproduce first, fix second, keep the test as a regression guard.
6. **Keep tests fast and isolated.**
   No network or real database; fake dependencies, reset state between tests.
7. **Name tests descriptively.**
   A name stating the behaviour beats a numbered test.
8. **Run tests automatically.**
   One command locally, and in CI on every push if you use GitHub.
9. **Read failures as information.**
   A failing test after a change means investigate, not delete the test.

## Quality checks

- [ ] Whole suite runs in seconds with one command
- [ ] New bug fixes arrive with a regression test
- [ ] Tests pass repeatedly in any order
- [ ] Coverage focuses on critical paths, not vanity percentages

## Pitfalls

- Testing only the happy path
- Tests that depend on today's date, network, or leftover files
- Mocking so much the test proves nothing
- Ignoring flaky tests until everyone stops trusting the suite
