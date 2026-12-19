---
name: multilingual-typesetting-design
description: Typeset multilingual documents handling scripts, direction, and text expansion.
---

# Multilingual Typesetting Design

Typeset multilingual documents handling scripts, direction, and text expansion.

## When to use
- A document or interface ships in several languages.
- Translated text expands and breaks layouts.
- Scripts need different fonts, line height, or direction.

## Inputs to gather first
- Language list and translation status.
- Script requirements per language.
- Layout constraints in print or UI.

## Workflow
1. Budget expansion space for languages that run long.
2. Choose fonts with real coverage for each script.
3. Set line height per script, not one global value.
4. Handle right-to-left mirroring for layout and icons.
5. Keep numbers, dates, and units localized correctly.
6. Proof with native readers before release.

## Quality checks
- [ ] No missing glyphs or fallback boxes in any language.
- [ ] Layouts survive the longest translation.
- [ ] RTL version mirrors correctly including navigation.
- [ ] Dates and numbers follow local conventions.

## Pitfalls
- Designing only in English and hoping translations fit.
- Using one font that lacks needed characters.
- Machine-translating legal text without review.

## Deliverable
Language layout specs, font coverage table, and proof checklist.

## Handoff note
Share the editable source alongside exports, note any assumptions about size,
materials, or platform specs, and flag what still needs a physical proof or
client approval before production money is spent.
