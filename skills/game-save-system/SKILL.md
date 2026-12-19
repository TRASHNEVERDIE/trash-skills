---
name: game-save-system
description: Implement reliable game saves with versioning, corruption protection, and cloud-ready design.
---

# Game Save System

A save system is a promise: player time will not be lost. Save atomically, version your format, validate on load, and test migration before shipping updates.

## When to use

- Adding save/load, checkpoints, or persistent progression to a game.
- Choosing save format, slots, autosave, and settings storage.
- Migrating saves between game versions without wiping progress.
- Handling corruption, cloud sync conflicts, and platform requirements.

## Workflow

1. **Define what to save** — Player state, world flags, inventory, settings (separate file), and metadata: version, timestamp, playtime.
   - Do not save derived values you can recompute.

2. **Pick a format** — JSON for readability/debugging, binary or compressed for size; include a schema version field from day one.
   - Never use language object serialisation that breaks across versions.

3. **Write atomically** — Write to a temp file, flush, then rename over the old save; keep one backup copy.
   - A crash mid-write must not destroy the only save.

4. **Validate on load** — Check version, required fields, ranges, and checksum; fall back to backup with a clear message.
   - Corrupt data should degrade gracefully, not crash-loop.

5. **Version and migrate** — Write migration steps v1 to v2 to v3 and test with real old saves before each release.
   - Deleting player progress in an update is unforgivable.

6. **Design autosave policy** — Autosave at checkpoints and major events, show a save icon, and never autosave during unwinnable states.
   - Manual slots protect players from soft-locks.

7. **Handle cloud conflicts** — Compare timestamps/version, ask or keep both copies, and never silently overwrite newer progress.
   - Test offline play then reconnect sync.

8. **Test failure cases** — Kill the game mid-save, truncate the file, fill the disk, and load saves from every shipped version.
   - Save bugs found by players are reputation damage.

## Quality checks

- [ ] Crash or power loss during saving never destroys previous progress.
- [ ] Old saves load after updates via tested migrations.
- [ ] Corrupt saves fall back to backup with understandable messaging.
- [ ] Settings persist separately from gameplay saves.
- [ ] Cloud conflict resolution never silently deletes progress.

## Pitfalls

- **Direct overwrite**: Writing straight to the save file corrupts it if interrupted; use temp+rename.
- **No version field**: Unversioned formats cannot migrate; add version before first release.
- **Saving everything**: Serialising whole scene graphs bloats and breaks; save minimal state.
- **Autosave soft-locks**: Saving mid-fall or in a death loop traps players; use safe checkpoints.
- **Testing only happy path**: Corruption and migration cases are where save systems fail.
