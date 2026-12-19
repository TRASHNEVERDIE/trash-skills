---
name: roblox-creator-store-assets
description: Create, publish, and use Creator Store assets for your own Roblox Studio game safely and legally.
---

# Roblox Creator Store Assets

Creator Store assets save time but carry quality, performance, and trust risks. Audit every model/script before it touches your published game.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Publishing your own models, meshes, or plugins to Creator Store
- Using third-party assets in your game safely
- Preparing assets with clean hierarchy, icons, and documentation

## Workflow

1. Asset type: model/mesh/decal/audio/plugin; only publish work you made or have rights to share, respecting review/IP rules.
2. Clean asset: remove stray scripts, test parts, personal data, game-system references; clear names, sensible PrimaryPart/pivot, intended anchoring.
3. Scripts: minimal, documented, Attribute-configurable; no obfuscated code, remote require() to unknown modules, or backdoor admin lists.
4. Performance: part count, texture size, mesh triangles, collision/query settings; test alone in empty baseplate.
5. Presentation: accurate thumbnail/title/description, usage instructions, version notes, stated license/terms (free use, credit, no resale).
6. Using others' assets: insert in test place, inspect scripts (require, HttpService, loadstring, TeleportService), check creator reputation, copy vetted parts only.
7. Attribution/rights: credit as required, never re-upload others' assets as your own, replace unclear-rights assets.
8. Versioning: source in version control, record asset id/version used, test updates in staging before live.
9. Moderation readiness: no copyrighted music/images/models, no misleading thumbnails; expect review delays, keep fallback.

### Auditing inserted asset (checklist sketch)

```luau
-- Search asset scripts for:
-- require(  HttpService  loadstring  TeleportService
-- Remove or understand every hit before publishing.
```

## Quality checks

- [ ] No unknown/obfuscated scripts or remote requires
- [ ] Only rights-cleared content published/used
- [ ] Asset tested alone: pivot, scale, collision, performance
- [ ] Thumbnail/description accurate
- [ ] Usage instructions and terms/credit written
- [ ] Asset id/version recorded; updates tested in staging

## Pitfalls

- Free models inserted into published game unaudited
- Re-uploading others' work as your own
- Copyrighted music/decals triggering moderation
- Thousands of parts/huge textures killing performance
- require() to module creator can change later
- No fallback when asset moderated/deleted
