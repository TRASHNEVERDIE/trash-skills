---
name: roblox-rojo-git-workflow
description: Sync Roblox code with Git using Rojo for reviews, branches, and backups.
---

# Roblox Rojo Git Workflow

Sync Roblox code with Git using Rojo for reviews, branches, and backups.

## When to use

Use Rojo when your team wants real version control and external editors for Luau code.

- Script-heavy games with multiple programmers.
- Code review before publishing updates.
- Recovering code after accidental deletion.

## Workflow

1. Install Rojo and define the project tree mapping folders to services.
2. Keep scripts as .luau files; keep building in Studio or as models.
3. Serve the project and connect the Studio plugin for live sync.
4. Commit small changes with messages explaining gameplay impact.
5. Branch for features; merge after playtesting in a staging place.
6. Add a .gitignore for local artifacts and place files.
7. Review diffs for remote changes and data schema edits especially.
8. Tag releases matching published versions.

## Quality checks

- A fresh clone plus Rojo serve recreates the codebase.
- Every published update maps to a commit or tag.
- Code review catches at least the obvious remote-validation gaps.
- Sync conflicts are resolved in Git, not by overwriting Studio.

## Pitfalls

- Syncing both directions carelessly overwrites work.
- Binary place files in Git bloat the repo.
- Secrets and API keys must never be committed.
- Rojo tree mismatches silently drop scripts from the place.

## Server authority

Version control protects code; server validation in that code protects players.
