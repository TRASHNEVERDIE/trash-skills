---
name: accessibility-screen-reader-testing
description: Test with real screen readers (NVDA, JAWS, VoiceOver) using structured passes for headings, landmarks, forms, and widgets.
---

# Accessibility Screen Reader Testing

Test with real screen readers (NVDA, JAWS, VoiceOver) using structured passes for headings, landmarks, forms, and widgets.

## When to use

- Automated checks pass but screen reader experience is confusing
- Headings/labels/alt text quality unknown
- Custom widgets announce wrong role/state

## Workflow

1. Pick matrix by audience: NVDA+Chrome/Firefox, JAWS+Chrome, VoiceOver+Safari (macOS/iOS); test at least one desktop + one mobile
2. Pass 1 structure: navigate by headings/landmarks — outline should make sense without visuals
3. Pass 2 forms: tab through, confirm label, required, error, hint announced per field
4. Pass 3 widgets: operate menu/tabs/dialog, confirm role, expanded/selected state, and value changes announced
5. Check images: informative alt concise, decorative alt='' , complex images have long description nearby
6. Log issues with SR/browser/version and exact announcement vs expected; retest fixes same matrix

### Example: Test script note

```
# NVDA: H = next heading, D = landmark, F = form field
# VoiceOver: VO+Cmd+H headings rotor; record announcement vs expected
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Heading/landmark outline navigable
- [ ] Form fields announce label+error correctly
- [ ] Widget states announced accurately

## Pitfalls

- Testing only with automated axe and assuming SR fine
- Alt text repeating filename or 'image of'
- Fixing for one SR quirk breaking standards for others

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
