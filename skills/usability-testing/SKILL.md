---
name: usability-testing
description: Run moderated and unmoderated usability tests that reveal where real users succeed, hesitate, or fail.
---

# Usability Testing

## When to use
- Before launching a new flow, redesign, or checkout.
- When analytics show drop-off but not the reason.
- Comparing two design variants for task completion.
- Checking accessibility with keyboard, zoom, or screen-reader users.

## Workflow
1. Define success: the tasks, completion criteria, and what counts as
   an error, a detour, or a request for help.
2. Write realistic scenarios without naming UI elements. Say "Buy the
   blue shoes in size 42" instead of "Click the blue Add button."
3. Recruit 5 participants per distinct audience for a qualitative round.
   More rounds with fixes between them beat one huge round.
4. Prepare the prototype or staging build, test accounts, fake payment
   data, and a backup plan if the build breaks.
5. Pilot the script on one person to catch confusing task wording.
6. Brief participants: "We are testing the design, not you. Please think
   aloud. There are no wrong answers."
7. Observe silently. Note first clicks, hesitations over about 5 seconds,
   backtracks, misread labels, and verbatim quotes.
8. Resist helping. If stuck, ask "What would you expect to happen?"
   before giving a hint, and log the assist.
9. After each task, ask a 1-7 ease rating and one open follow-up:
   "What was the hardest part?"
10. Score completion, time, errors, and assists per task. Do not average
    away a total failure on a critical task.
11. Prioritize fixes by severity times frequency: blockers first, then
    repeated confusion, then cosmetic issues.
12. Retest the fixed flow with fresh participants to confirm improvement.

## Quality checks
- Tasks reflect real goals, not a guided tour of features.
- Participants match the audience's skill, device, and language.
- Findings separate observed behavior from moderator opinion.
- Critical paths are tested on a small phone screen, not only desktop.
- Contrast, focus order, and touch targets are checked alongside tasks.
- Every severe issue has an owner and a retest plan.

## Pitfalls
- Leading participants with hints, nods, or "you're almost there."
- Testing only the happy path with perfect data and fast internet.
- Recruiting designers who critique pixels instead of doing tasks.
- Reporting satisfaction scores while ignoring failed completions.
- Fixing everything at once, so nobody knows what helped.
- Using real personal or payment data in a test environment.
