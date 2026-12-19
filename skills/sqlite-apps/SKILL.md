---
name: sqlite-apps
description: Build local-first apps with SQLite for fast, offline, single-file storage.
---

# SQLite Apps

SQLite is a full SQL database in one file, built into phones. Perfect for notes,
inventory, game saves, and offline-first tools.

## When to use

- Adding offline storage to a mobile or desktop app
- Replacing fragile JSON files with real queries
- Building a personal tracker or small shop inventory
- Prototyping before moving to a server database

## Workflow

1. **Decide the schema.**
   Tables, keys, and indexes as with any SQL database; keep it small.
2. **Enable foreign keys.**
   Run `PRAGMA foreign_keys = ON` on every connection; it is off by default.
3. **Use WAL mode.**
   `PRAGMA journal_mode = WAL` improves concurrent read/write behaviour.
4. **Wrap writes in transactions.**
   Batch inserts in one transaction for speed and atomicity.
5. **Plan migrations early.**
   Track `PRAGMA user_version`; write step-by-step upgrades, test on old data.
6. **Parameterise every query.**
   Placeholders only, even for local apps; habits protect future code.
7. **Back up safely.**
   Use the backup API or `VACUUM INTO`; copying a live WAL file can corrupt.
8. **Know when to outgrow it.**
   Many simultaneous writers or multi-device sync means a server database.

## Quality checks

- [ ] App upgrades migrate old databases without data loss
- [ ] Killing the app mid-write leaves data consistent
- [ ] Database file stays a sane size; VACUUM after big deletions
- [ ] Queries use indexes, checked with EXPLAIN QUERY PLAN

## Pitfalls

- Copying the database file while the app is writing
- Storing images as blobs when files plus paths work better
- Skipping migrations and wiping user data on update
- Treating SQLite as multi-user server storage
- Tip: inspect any database quickly with the `sqlite3` CLI and `.tables`,
  which is faster than adding debug screens to your app.
