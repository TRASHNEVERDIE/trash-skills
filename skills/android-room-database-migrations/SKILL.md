---
name: android-room-database-migrations
description: Evolve an Android Room database schema safely with explicit migrations, schema export, and migration tests.
---

# Android Room Database Migrations

Room migrations protect user data across app updates. Every version bump needs a tested path from each previously shipped version.

## When to use

- Adding a column, table, index, or foreign key to an existing Room database
- Renaming or splitting tables while preserving offline user data
- Fixing a schema mistake discovered after release

## Key concepts

- @Database version and exportSchema with checked-in schema JSON files
- Migration objects with execSQL for ALTER TABLE and CREATE INDEX
- AutoMigration for simple additions, manual migration for transforms
- MigrationTestHelper with Room.inMemoryDatabaseBuilder

## Workflow

1. Export and commit the current schema JSON before changing any entity
2. Bump the database version by exactly one per shipped schema change
3. Write the migration SQL, recreating the table when SQLite cannot alter it in place
4. Copy data with INSERT INTO new_table SELECT, mapping renamed or transformed columns explicitly
5. Register every migration in Room.databaseBuilder.addMigrations, never fallbackToDestructiveMigration in release
6. Write a migration test that creates the old schema, inserts representative rows, migrates, and asserts values survive
7. Run the full test suite and verify the new schema JSON matches the generated one

## Quality checks

- Upgrading from the oldest supported version keeps all rows and relationships
- Fresh installs and migrated installs end with identical schemas
- No destructive fallback is reachable in the release build
- Foreign keys and indices exist after migration, checked via PRAGMA

## Pitfalls

- Editing an entity without bumping the version, causing an identity hash crash
- Testing only fresh installs and never the upgrade path real users take
- Losing data when recreating a table because a column was omitted from the SELECT
- Using destructive migration in production to save time
