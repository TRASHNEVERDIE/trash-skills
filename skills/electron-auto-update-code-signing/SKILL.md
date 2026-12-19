---
name: electron-auto-update-code-signing
description: Ship Electron desktop apps with code signing, notarization, and auto-updates users can trust.
---

# Electron Auto Update Code Signing

Unsigned desktop apps trigger scary warnings and broken updates. Signing and a tested update channel are part of the product.

## When to use

- Distributing an Electron app outside an app store
- Setting up auto-updates with staged rollout
- Fixing Gatekeeper or SmartScreen warnings for users

## Key concepts

- electron-builder or Electron Forge packaging
- Apple Developer ID signing and notarization
- Windows Authenticode signing and timestamping
- electron-updater with release channels and differential updates

## Workflow

1. Obtain signing certificates early; Apple and Windows processes take time
2. Configure packaging with app ID, icons, and hardened runtime entitlements
3. Sign and notarize macOS builds, staple the ticket, and verify with spctl
4. Sign Windows installers with timestamping so signatures outlive certificates
5. Publish updates to a channel with staged rollout and a kill switch
6. Test updating from the previous public version, not only fresh installs
7. Keep signing keys in CI secrets with restricted access

## Quality checks

- Fresh installs open without Gatekeeper or SmartScreen blocks
- Existing users update in place and keep their data
- A bad update can be halted before reaching everyone
- Builds are reproducible from CI, not one developer's laptop

## Pitfalls

- Shipping unsigned builds and telling users to bypass warnings
- Testing updates only from the same version
- Storing signing certificates in the repository
- Forgetting notarization stapling so offline installs fail
