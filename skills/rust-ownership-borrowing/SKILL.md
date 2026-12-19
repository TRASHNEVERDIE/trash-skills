---
name: rust-ownership-borrowing
description: Master Rust ownership, borrowing, lifetimes, and smart pointers to write safe, fast code.
---

# Rust Ownership Borrowing

Master Rust ownership, borrowing, lifetimes, and smart pointers to write safe, fast code.

## When to use

- The task involves rust ownership borrowing and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Decide ownership first: which value owns the data, and who merely borrows it for a while.
2. Prefer references over clones; clone only at clear boundaries where cost is measured and acceptable.
3. Use lifetimes to express relationships the compiler cannot infer, and keep them as short as possible.
4. Reach for Rc or Arc only when shared ownership is genuinely required, and pair with RefCell or Mutex for mutation.
5. Model state with enums and exhaustive matching so invalid states cannot be represented.
6. Return Result with a typed error enum instead of panicking on recoverable failures.
7. Split large functions when the borrow checker complains; it often signals tangled responsibilities.
8. Run clippy and read its suggestions as design feedback, not just lint noise.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Cloning everything to appease the borrow checker and losing performance.
- Using unsafe to bypass a borrow problem that a redesign would solve.
- Long-lived mutable borrows that block all other access.
- Panicking with unwrap on user input in production paths.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
