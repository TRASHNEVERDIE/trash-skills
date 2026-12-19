---
name: flutter-flavor-environment-config
description: Configure Flutter flavors for development, staging, and production with separate endpoints, icons, and app identities.
---

# Flutter Flavor Environment Config

Flavors keep environments installable side by side and prevent staging builds from touching production data. Configuration should fail loudly when wrong.

## When to use

- Separate dev, staging, and production backends
- Client-specific builds with different branding
- QA builds that must not reach production services

## Key concepts

- Flutter --flavor with Android productFlavors and iOS schemes
- --dart-define environment values and compile-time constants
- Per-flavor app icons, names, and bundle IDs
- Firebase projects per environment

## Workflow

1. Define environments and what differs: endpoint, keys, branding, analytics
2. Create Android flavors and iOS schemes with matching names
3. Pass configuration via dart-define from CI, never commit production secrets
4. Give non-production builds distinct icons and name suffixes
5. Point each flavor at its own Firebase project and backend
6. Fail startup with a clear message if required config is missing
7. Document how to run and build each flavor for new team members

## Quality checks

- Dev, staging, and production builds install side by side
- Staging builds cannot write to production data
- Missing configuration fails fast with a readable error
- CI builds the intended flavor for each release channel

## Pitfalls

- One Firebase project shared across environments
- Production API keys committed in flavor config files
- Identical icons causing testers to report bugs against the wrong build
- Environment checks scattered as string comparisons through the code
