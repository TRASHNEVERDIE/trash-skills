---
name: unreal-save-game-slot-system
description: Implement Unreal SaveGame slots with versioning, settings separation, and corruption recovery.
---

# Unreal Save Game Slot System

A save system is a promise to the player. Versioning and atomic writes keep that promise across patches and crashes.

## When to use

- Multiple save slots plus autosave are required
- Patch will change saved data structures
- Settings must persist separately from progress

## Workflow

1. **Separate settings from progress**
   One SaveGame class for settings, one per slot for progress, so deleting a save never resets volume.

2. **Version every save**
   Store a save version integer; on load, migrate old fields with defaults instead of failing.

3. **Save references, not pointers**
   Store actor class paths, transforms, and IDs; respawn and rebind on load rather than serializing live objects.

4. **Write atomically**
   Save to a temp slot then rename or copy over, keeping the previous save as backup if power dies mid-write.

5. **Validate on load**
   Check version, checksum or sanity ranges, and fall back to backup or new game with a clear message.

6. **Show useful slot metadata**
   Store timestamp, playtime, location name, and thumbnail path so the load screen helps players choose.

## Quality checks

- Save from the previous build loads after adding a new field
- Killing the process mid-save leaves a loadable backup
- Autosave never overwrites the player's only manual slot
- Load screen shows accurate time and place for each slot

## Pitfalls

- Saving raw pointers or component references that die on load
- One giant save object rewritten every few seconds
- No version field, making the first patch break all saves
- Trusting save data ranges, allowing corrupted values to soft-lock
