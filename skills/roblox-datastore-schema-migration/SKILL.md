---
name: roblox-datastore-schema-migration
description: Evolve saved player data safely with versioned schemas and stepwise migrations.
---

# Roblox Datastore Schema Migration

Evolve saved player data safely with versioned schemas and stepwise migrations.

## When to use

Use this before changing the shape of saved data in a live game with existing players.

- Renaming fields, splitting currencies, or adding inventories.
- Changing item ids or rarity tiers.
- Retiring old systems whose data must convert, not vanish.

## Workflow

1. Add a `version` number to every profile; default old saves to version 1.
2. Write one migration function per version step, e.g. v2 to v3, each pure and idempotent.
3. Run migrations in order on load, before any gameplay code reads the profile.
4. Fill new fields with safe defaults; never assume old saves contain them.
5. Backfill derived values (total earned, playtime) conservatively, not optimistically.
6. Keep removed fields for one release so rollback stays possible.
7. Test migrations against hand-written old-save fixtures for each version.
8. Log migration counts so you know when old versions are extinct.

## Quality checks

- A version-1 fixture loads into the current schema without errors.
- Running migration twice produces the same result as once.
- No player's currency or items decrease due to a rename.
- New players skip migrations and start at the current version.

## Pitfalls

- Migrating inside UpdateAsync with yields can fail the whole save.
- Deleting fields immediately makes emergency rollback destructive.
- Silent defaulting can mask real corruption; log unexpected shapes.
- Changing meaning of a field without bumping version corrupts history.

## Server authority

Migrations run server-side on load; the migrated profile is saved back only through normal server saves.
