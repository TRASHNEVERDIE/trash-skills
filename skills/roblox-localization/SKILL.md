---
name: roblox-localization
description: Localize your own Roblox Studio game with translation tables, locale-aware UI, and testing.
---

# Roblox Localization

Localization is string discipline plus layout flexibility. Use keys from the start, give translators context, test long languages before shipping.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Translating UI, dialogue, items, and tutorials for other regions
- Using Roblox LocalizationService and translation tables
- Fixing text overflow, plural, and number/date formatting

## Workflow

1. Extract strings: every player-facing string gets a key; no concatenated sentence fragments.
2. LocalizationService Translator, TranslateByKey with source fallback; Creator Dashboard table/CSV workflow.
3. Translator context: notes for ambiguous words, placeholders ({count}), where text appears; placeholders stay intact.
4. Layout: TextScaled with constraints/auto-size, allow 30-40% longer text, test RTL if targeted.
5. Numbers/dates/currency: locale-aware separators; do not hard-code currency symbol/date order.
6. Plurals: separate singular/plural keys or full-sentence variants; never build sentences from pieces.
7. Fonts supporting target scripts (accents, Cyrillic, CJK, Thai); test missing glyphs.
8. Testing: force locales in Studio, screenshot key screens in longest language, check truncation/fit.
9. Rollout: source complete first, add languages by playerbase data, graceful fallback, update table each release.

### Translating by key (sketch)

```luau
local translator = LocalizationService:GetTranslatorForPlayer(player)
local text = translator:TranslateByKey('quest_collect', {count = 5})
-- source: 'Collect {count} fuses'
label.Text = text
```

## Quality checks

- [ ] No hard-coded player-facing strings in scripts/UI
- [ ] Longest language fits buttons/dialogue
- [ ] Placeholders survive translation, render correctly
- [ ] Missing translations fall back, not blank/key
- [ ] Fonts render target scripts without boxes
- [ ] Key screens checked in a long language

## Pitfalls

- Concatenating fragments breaking other grammars
- Fixed buttons sized exactly to English
- Keys with no context/placeholder explanation
- Hard-coded currency/date formats
- Translating menus, forgetting items/dialogue/tutorial
- Machine translation for monetization text unreviewed
