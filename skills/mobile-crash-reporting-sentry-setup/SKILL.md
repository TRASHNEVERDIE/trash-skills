---
name: mobile-crash-reporting-sentry-setup
description: Add mobile crash and error reporting with Sentry, symbolication, release tracking, and privacy-conscious data scrubbing.
---

# Mobile Crash Reporting Sentry Setup

Crash reporting only helps if stack traces are readable and releases are identifiable. Scrub personal data before events leave the device.

## When to use

- Diagnosing production crashes on Android, iOS, Flutter, or React Native
- Tracking error rates per release and rollout stage
- Catching non-fatal errors in critical flows

## Key concepts

- Sentry SDK initialisation and DSN management
- Debug symbol and mapping file uploads per release
- Breadcrumbs, tags, and release health sessions
- beforeSend scrubbing of PII and tokens

## Workflow

1. Install the platform SDK and initialise early, before other startup code
2. Tag events with release version, build, environment, and rollout stage
3. Upload mapping files, dSYMs, or source maps in CI for every release
4. Scrub personal data, tokens, and request bodies in beforeSend
5. Capture non-fatal errors at boundaries with context, not everywhere
6. Set alerts on new issues and crash-rate regressions per release
7. Verify with a deliberate test crash in a staging build

## Quality checks

- Test crashes arrive symbolicated with readable stack traces
- Events contain no passwords, tokens, or personal data
- Release health shows crash-free rate per version
- Alerts reach the team with links to the exact issue

## Pitfalls

- Shipping without symbol uploads and staring at obfuscated traces
- Sending full request payloads containing user data
- Initialising after the code most likely to crash at startup
- Alerting on every event until the team ignores all of them
