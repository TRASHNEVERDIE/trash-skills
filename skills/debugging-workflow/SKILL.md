---
name: debugging-workflow
description: Debug software systematically by reproducing the problem, isolating causes, and verifying fixes instead of guessing.
---

# Debugging Workflow

## When to use

Use this skill whenever software behaves unexpectedly: errors,
wrong output, crashes, slowness, or intermittent failures. It
applies to web apps, scripts, bots, and integrations.

The method is the same regardless of language: observe, hypothesize,
test, and verify. Guessing and changing things at random is how
small bugs become large ones.

## Step 1: Reproduce reliably

- Write down exact steps that trigger the problem.
- Note inputs, environment, versions, and timing.
- Determine frequency: always, sometimes, or only under load?
- If it cannot be reproduced, gather more evidence before changing
  code: logs, timestamps, user reports, and recent changes.

A bug you can trigger on demand is halfway fixed. A bug you cannot
trigger needs instrumentation, not speculation.

## Step 2: Read the evidence

- Read the full error message and stack trace, not just the first
  line. The cause is often named plainly.
- Check logs around the failure time, including warnings before it.
- Review recent changes: code, configuration, dependencies, data.
  Most new bugs arrive with a recent change.
- Confirm assumptions about the environment: which version is
  actually running, which configuration is loaded, which database
  is connected.

## Step 3: Form one hypothesis

State a specific, testable explanation: "The total is wrong because
discount is applied twice when a coupon is present." Vague ideas
like "something is broken in checkout" cannot be tested.

Rank hypotheses by likelihood and ease of testing. Test the cheap,
likely ones first.

## Step 4: Isolate

- Narrow the failing input to the smallest case that still fails.
- Binary search: disable or bypass half the suspect path, see if
  the bug remains, repeat.
- Add temporary logging at boundaries: inputs entering a function,
  outputs leaving it.
- Compare working and broken cases side by side. The difference is
  usually the clue.
- Check data, not just code. Corrupt or unexpected data mimics code
  bugs.

Change one variable at a time. Changing three things and seeing
improvement teaches nothing and may hide the real cause.

## Step 5: Fix the root cause

- Prefer fixing the underlying cause over patching the symptom.
  A null check that hides missing data may convert a loud bug into
  silent wrong results.
- Keep the fix minimal and focused. Refactoring during a bug fix
  mixes risks.
- Consider sibling cases: if this input broke it, what about similar
  inputs elsewhere?

## Step 6: Verify

- Re-run the original reproduction steps. The bug must be gone for
  the stated reason, not by coincidence.
- Run relevant automated tests, and add a regression test that
  fails without the fix.
- Test nearby behavior to confirm nothing else broke.
- For intermittent bugs, run the scenario repeatedly or under the
  conditions that previously triggered it.

## Step 7: Clean up and record

- Remove temporary logging and debug code.
- Note the cause and fix in a commit message or issue comment.
- If the bug reached users, consider what monitoring would have
  caught it earlier, and add it if cheap.

## Special situations

### Intermittent failures

Suspect timing, race conditions, caching, resource limits, and
external dependencies. Log timestamps and identifiers so separate
events can be correlated. Do not declare victory after one pass.

### Performance problems

Measure before optimizing. Profile to find where time actually
goes; intuition about hot spots is often wrong. Fix the largest
measured cost, re-measure, repeat.

### Works on my machine

Compare environments systematically: versions, configuration,
data, permissions, and network. The difference list is the suspect
list.

## Quality checks

- Can you explain the cause in one or two sentences?
- Does a test now guard against regression?
- Did the fix change only what it needed to?
- Were temporary changes removed?
- Would monitoring catch this class of failure next time?

## Common pitfalls

- Changing code before reproducing the problem.
- Reading only the top line of an error.
- Fixing symptoms and shipping silent data corruption.
- Debugging by restarting until it works, without learning why.
- Blaming the framework or provider before checking local inputs.
- Leaving debug output, test accounts, or weakened security behind.
- Declaring an intermittent bug fixed without repeated testing.

## Mindset

Treat debugging as investigation, not combat. The system is doing
exactly what it was told; the task is finding where the telling
diverged from the intention. Calm, written notes beat memory,
especially under time pressure.
