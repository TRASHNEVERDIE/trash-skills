---
name: react-native-offline-storage-mmkv
description: Persist React Native state fast with MMKV, encryption, and a clear boundary between cache and source of truth.
---

# React Native Offline Storage Mmkv

MMKV is a fast synchronous key-value store, ideal for settings and session state. It is not a relational database for complex offline data.

## When to use

- Persisting settings, tokens, and onboarding state across launches
- Caching API responses for instant startup rendering
- Migrating away from slow AsyncStorage

## Key concepts

- react-native-mmkv instances with optional encryption key
- Synchronous get and set with typed helpers
- useMMKVString, useMMKVBoolean, and listener hooks
- Storage versioning and migration on app upgrade

## Workflow

1. Classify data: settings and cache in MMKV, relational offline data in SQLite
2. Create separate instances for user data versus app config so logout clears one cleanly
3. Wrap access in typed helpers so keys and types live in one module
4. Encrypt the instance holding tokens, with the key in secure storage
5. Version the stored schema and migrate or discard stale shapes on upgrade
6. Benchmark startup reads and keep synchronous access off hot render paths
7. Clear user instance and verify no residue after logout

## Quality checks

- Cold start renders with persisted settings and no flash of defaults
- Logout removes all user-scoped keys
- Corrupt or outdated stored values fall back to defaults without crashing
- No sensitive data sits in an unencrypted instance

## Pitfalls

- Storing large JSON blobs and parsing them on every render
- Scattering raw string keys across the codebase until collisions occur
- Treating cache as truth and never expiring stale responses
- Keeping refresh tokens in plain storage readable on rooted devices
