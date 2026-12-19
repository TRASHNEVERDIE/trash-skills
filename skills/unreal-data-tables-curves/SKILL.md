---
name: unreal-data-tables-curves
description: Drive Unreal gameplay numbers with Data Tables, Curve Tables, and data assets that designers can tune safely.
---

# Unreal Data Tables and Curves

Drive Unreal gameplay numbers with Data Tables, Curve Tables, and data assets that designers can tune safely.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Balance numbers are buried in Blueprint graphs.
- Designers need spreadsheet-like editing with version control.
- Difficulty and progression need smooth curves, not constants.

## Inputs to gather

- Data categories: weapons, enemies, XP, prices
- Fields, types, and valid ranges per category
- Who tunes and how changes are reviewed

## Workflow

1. **Define row structs.** One struct per table with typed fields, defaults, and tooltips explaining units.
2. **Import/export CSV.** Round-trip tables to spreadsheets for bulk edits; diff CSVs in version control.
3. **Use curves for scaling.** Curve assets for damage falloff, XP growth, and spawn rates over time/level.
4. **Validate references.** Editor checks for missing meshes/sounds in rows before cook.
5. **Cache lookups.** Load tables once into maps at startup; never search rows per frame.
6. **Version balance changes.** Tag table revisions with patch notes so regressions trace to a tuning change.
7. **Provide fallback rows.** Missing ID returns a safe default and logs loudly instead of crashing.

## Quality checks

- [ ] Designers tune without opening Blueprints.
- [ ] CSV diffs show exactly what changed between builds.
- [ ] Curves are monotonic where design requires it.
- [ ] No per-frame table searches in gameplay code.

## Pitfalls

- Row names as magic strings typed differently in three places.
- Editing the CSV and the asset independently until they diverge.
- Curves with accidental spikes from stray keyframes.
- Balance values duplicated in code 'just in case'.

**Deliverable:** Typed data tables with CSV workflow, curves, and validation checks.
