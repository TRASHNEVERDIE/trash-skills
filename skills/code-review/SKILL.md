---
name: code-review
description: Review code changes for correctness, clarity, and risk without nitpicking style.
---

# Code Review

## When to use

- A pull request, patch, or diff is ready and needs a second pair of eyes.
- You are checking your own change before asking someone else to look.
- A bug fix needs verification that it fixes the cause, not only the symptom.
- A refactor claims to change no behavior and that claim needs testing.

Do not use this as a substitute for running the code. Review plus tests
together catch far more than either one alone.

## Before you start

1. Read the description of the change first. What problem is it solving?
2. Note the scope: which files, which layers, and what should stay untouched.
3. Check how to run the relevant tests, linter, and type checker locally.
4. If the change is huge, ask for it to be split, or review it in layers:
   data model first, then logic, then interface, then tests.

## Workflow

### 1. Get the shape of the change

- Skim the file list and the size of each diff.
- Flag unrelated changes mixed into the same patch.
- Look for deleted tests, weakened assertions, or skipped cases.

### 2. Read for correctness

- Trace the main path from input to output with a concrete example.
- Check edge cases: empty input, null or missing values, zero, very large
  values, duplicate entries, and out-of-order events.
- Verify error handling: failures should be visible, not silently swallowed.
- Check concurrency assumptions if shared state is involved.
- Confirm resources are closed: files, connections, subscriptions, timers.

### 3. Read for clarity

- Names should say what a thing is or does without needing a comment.
- A function doing three jobs is a candidate for splitting.
- Comments should explain why, not repeat what the code already says.
- Duplicated logic in two places will drift; suggest one shared helper.

### 4. Read for risk

- Security: unvalidated input, string-built queries, secrets in code or logs,
  missing permission checks on new endpoints.
- Data: migrations that cannot be rolled back, destructive updates without
  a backup or a guard condition.
- Performance: loops that query inside them, unbounded lists, missing indexes
  on new lookup fields.
- Compatibility: changed response shapes, renamed fields, or removed options
  that other callers may still depend on.

### 5. Check the tests

- New behavior should come with a test that fails without the change.
- Bug fixes should include a regression test reproducing the original bug.
- Tests should assert outcomes, not mirror the implementation step by step.
- Watch for flaky patterns: real time, real network, shared global state.

### 6. Write the feedback

- Lead with blocking issues, then suggestions, then small nits. Label them.
- For each issue, say where it is, why it matters, and what could fix it.
- Ask questions when intent is unclear instead of assuming a mistake.
- Acknowledge good parts specifically, not with generic praise.
- Keep tone about the code, never about the person.

## Quality checks

- [ ] I understood the purpose before judging the implementation.
- [ ] I ran, or confirmed the author ran, tests and linters.
- [ ] Every blocking comment explains the concrete failure it prevents.
- [ ] I checked edge cases and error paths, not only the happy path.
- [ ] I verified tests exist for new behavior and the fixed bug.
- [ ] My comments are actionable and sorted by severity.

## Common pitfalls

- Approving from the file list without reading the actual logic.
- Spending all comments on formatting that an automated formatter owns.
- Suggesting a rewrite when a small, local fix would do.
- Missing that a "small" change alters a public interface.
- Reviewing only the diff and ignoring how callers use the changed code.
- Blocking on personal style preferences presented as rules.
- Forgetting to re-check after the author pushes fixes.
