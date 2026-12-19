---
name: rtl-website-localization-checks
description: Localize websites for right-to-left languages with correct mirroring, bidi text, and numeral handling.
---

# Rtl Website Localization Checks

Localize websites for right-to-left languages with correct mirroring, bidi text, and numeral handling.

## When to use

- Your Arabic or Hebrew site layout breaks with mixed-direction text.
- Icons and numbers display in wrong order.
- You want a repeatable practice routine rather than one-off tips.

## Workflow

1. Set dir=rtl and lang attributes properly; use CSS logical properties instead of left/right.
2. Mirror layout and directional icons (back arrows, progress) but not logos, clocks, or media controls.
3. Test bidi embedding: English brand names, emails, and numbers inside RTL sentences.
4. Choose numeral system per locale: Western digits, Arabic-Indic, or Eastern Arabic-Indic consistently.
5. Check forms: labels, placeholders, validation messages, and date/number inputs in RTL flow.
6. Verify fonts support the script with proper shaping and line-height for diacritics.
7. Test with real translated content, not pseudo-text, on mobile widths.

## Quality checks

- Layout mirrors correctly without broken components.
- Mixed-direction strings display in logical order.
- Numerals follow the locale convention consistently.
- Forms are completable entirely in RTL flow.

## Pitfalls

- Flipping text alignment but not layout structure.
- Mirroring icons that should never flip.
- Hard-coding left/right CSS throughout.
- Testing only with short placeholder strings.

## Practice rhythm

- Prepare terminology and names before every assignment; never improvise key terms live.
- Keep a project glossary and reuse approved equivalents consistently across sessions.
- Review recordings or drafts against the source, marking omissions, additions, and shifts.
- Note every intervention or translator's note so decisions stay transparent and auditable.
- Rest and rotate on long assignments; accuracy drops measurably with fatigue.
