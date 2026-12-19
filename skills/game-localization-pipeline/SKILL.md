---
name: game-localization-pipeline
description: Prepare a game for localization: string extraction, context, fonts, and QA in each language.
---

# Game Localization Pipeline

Prepare a game for localization: string extraction, context, fonts, and QA in each language.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Text is hardcoded and untranslatable
- Translations overflow UI or break variables
- Cultural issues appear after launch

## Workflow
1. **Externalize all strings** — Keys with context notes, screenshots, and character limits for translators.
   Verify this step in a playable build or simulation before moving on.
2. **Plural and gender rules** — Use ICU-style formats; never concatenate sentence fragments.
   Verify this step in a playable build or simulation before moving on.
3. **Font coverage** — Test Latin, Cyrillic, CJK, Arabic RTL, and Thai shaping before choosing fonts.
   Verify this step in a playable build or simulation before moving on.
4. **UI that stretches** — Flexible buttons, wrapping labels, and pseudo-localization to find overflow early.
   Verify this step in a playable build or simulation before moving on.
5. **Numbers, dates, currency** — Locale formatting for every displayed value, including in saves and leaderboards.
   Verify this step in a playable build or simulation before moving on.
6. **Voice and lip-sync plan** — Decide dub versus subtitles per market based on budget and genre.
   Verify this step in a playable build or simulation before moving on.
7. **Cultural review** — Symbols, gestures, humor, and historical content checked by native reviewers.
   Verify this step in a playable build or simulation before moving on.
8. **In-context QA** — Play each language build; automated checks catch missing keys and broken placeholders.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] No hardcoded player-facing strings
- [ ] Pseudo-localization passes without overflow
- [ ] RTL and CJK render correctly
- [ ] Every language build is playtested

## Pitfalls
- Concatenated sentences translators cannot fix
- Fixed-width buttons for German text
- Machine translation with no review for story text
- Fonts missing glyphs for launch languages

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.
