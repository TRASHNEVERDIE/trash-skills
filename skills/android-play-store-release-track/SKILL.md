---
name: android-play-store-release-track
description: Ship Android releases through Play Console tracks with staged rollout, pre-launch reports, and halt criteria.
---

# Android Play Store Release Track

A staged rollout turns a bad release into a small incident instead of a store-wide one. Decide halt thresholds before you press release.

## When to use

- Publishing a new version to internal, closed, open, then production tracks
- Rolling out a risky change to a percentage of users first
- Responding to a crash spike mid-rollout

## Key concepts

- Android App Bundle (.aab) with Play App Signing
- Internal, closed, open testing, and production tracks
- Staged rollout percentages and halt/resume controls
- Pre-launch report, vitals, and Android vitals crash thresholds

## Workflow

1. Build a signed release bundle with a versionCode higher than every previous upload
2. Upload to internal testing and install from Play, not sideload, to catch signing and split issues
3. Review the pre-launch report for crashes, accessibility, and security warnings
4. Promote to a small production percentage such as 5 or 10 percent
5. Watch crash-free rate, ANRs, and reviews against pre-agreed halt thresholds for at least a day
6. Increase rollout in steps, keeping the previous version ready to halt to
7. Write release notes per language that describe user-visible changes, not internal refactors

## Quality checks

- The store listing, screenshots, and data-safety section match the new build
- Crash-free sessions stay at or above the previous release baseline
- Halt and rollback steps are written down and known to whoever is on call
- Version code, name, and mapping files are archived for crash deobfuscation

## Pitfalls

- Going straight to 100 percent production on a Friday evening
- Reusing a versionCode and losing time to upload rejection
- Ignoring pre-launch report crashes because they happen on unfamiliar devices
- Updating the data-safety form after release instead of before
