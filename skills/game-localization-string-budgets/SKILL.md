---
name: game-localization-string-budgets
description: Localize game UI strings within character limits while preserving variables, tone, and context.
---

# Game Localization String Budgets

Localize game UI strings within character limits while preserving variables, tone, and context.

## When to use

- Translated game text overflows buttons and dialogue boxes.
- Placeholders like {player} break when reordered carelessly.
- You want a repeatable practice routine rather than one-off tips.

## Workflow

1. Request context for every string: screenshot, speaker, and where it appears in the UI.
2. Respect character budgets per element; buttons and HUD labels need the shortest forms.
3. Protect variables and markup: {count}, %s, color tags must survive translation intact.
4. Handle plural rules per language; some need three or more plural forms.
5. Keep a termbase for items, skills, and factions so names stay consistent.
6. Test in-engine with longest-language builds, checking truncation and line breaks.
7. Flag source strings that are ambiguous or untranslatable without context.

## Quality checks

- No UI overflow in the longest target language.
- Variables render correctly in every string.
- Terminology matches across menus and dialogue.
- Plurals are grammatically correct for all counts.

## Pitfalls

- Translating strings blind without screenshots.
- Breaking placeholders during word reordering.
- Literal translations that exceed button space.
- Inconsistent item names between shop and inventory.

## Practice rhythm

- Prepare terminology and names before every assignment; never improvise key terms live.
- Keep a project glossary and reuse approved equivalents consistently across sessions.
- Review recordings or drafts against the source, marking omissions, additions, and shifts.
- Note every intervention or translator's note so decisions stay transparent and auditable.
- Rest and rotate on long assignments; accuracy drops measurably with fatigue.
