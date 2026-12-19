---
name: electron-desktop-apps
description: Build secure Electron desktop apps with context isolation, IPC design, and auto-updates.
---

# Electron Desktop Apps

Build secure Electron desktop apps with context isolation, IPC design, and auto-updates.

## When to use

- The task involves electron desktop apps and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Enable context isolation and disable node integration in renderers; expose a narrow preload API.
2. Design IPC channels as typed request-response pairs and validate every argument in the main process.
3. Keep heavy work and file access in the main process or utility processes, never blocking the UI thread.
4. Sign and notarize builds per platform and test installers on clean machines or VMs.
5. Implement auto-update with staged rollout and a way to halt a bad release quickly.
6. Persist user data in the OS app-data directory with atomic writes and a migration path.
7. Audit bundle size and startup time; lazy-load heavy renderer features.
8. Test offline behavior and corrupted-state recovery, the two states desktop users hit most.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Exposing full Node APIs to the renderer, turning any XSS into code execution.
- Unvalidated IPC letting a compromised renderer read arbitrary files.
- Storing settings in the install directory that updates wipe out.
- Shipping unsigned builds that operating systems block or warn against.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
