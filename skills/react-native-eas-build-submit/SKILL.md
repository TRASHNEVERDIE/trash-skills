---
name: react-native-eas-build-submit
description: Build and submit React Native apps with Expo EAS Build profiles, credentials, and store submission automation.
---

# React Native Eas Build Submit

EAS moves native builds to the cloud, but credentials and profiles still need deliberate management. Treat eas.json as release infrastructure.

## When to use

- Building iOS apps without a local Mac
- Automating TestFlight and Play internal-track submissions
- Managing development, preview, and production build profiles

## Key concepts

- eas.json build profiles and environment variables
- Managed versus bare workflow and config plugins
- EAS credentials for signing certificates and keystores
- eas submit for App Store Connect and Play Console

## Workflow

1. Define development, preview, and production profiles with distinct channels and env vars
2. Let EAS manage credentials initially, then document who owns each certificate
3. Set app version and build numbers through app config with auto-increment where safe
4. Build preview profiles for testers and production only from the release branch
5. Submit to TestFlight and Play internal track first, never straight to production
6. Keep secrets in EAS environment variables, not in eas.json or the repo
7. Record build IDs and store versions in release notes for traceability

## Quality checks

- A clean checkout builds successfully on EAS for both platforms
- Preview and production builds point at different backends
- Credentials are backed up and their expiry dates are tracked
- Submission reaches testers without manual store-console steps

## Pitfalls

- Committing signing keys or API secrets to the repository
- Using production profile for everyday testing and polluting store tracks
- Forgetting that native config changes need a new build, not an OTA update
- Letting certificates expire unnoticed until release day
