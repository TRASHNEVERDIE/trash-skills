---
name: component-api-documentation
description: Document component APIs (props, slots, events, accessibility) so designers and developers use components correctly the first time.
---

# Component Api Documentation

Document component APIs (props, slots, events, accessibility) so designers and developers use components correctly the first time.

## When to use

- Publishing components for other teams to consume
- Support questions repeat the same usage mistakes
- Design and code APIs have drifted apart

## Workflow

1. **Lead with purpose and anatomy** — what the component is for, labeled diagram of parts, and when not to use it.
2. **Table the API** — props/properties with type, default, and effect; align Figma property names with code prop names.
3. **Show composition patterns** — slots, nesting rules, and 3-5 real examples from simple to complex.
4. **Document states and behavior** — interaction, keyboard support, focus management, and error handling.
5. **Write accessibility notes** — roles, labels consumers must supply, contrast constraints, and tested assistive-tech behavior.
6. **Include content guidelines** — label length, capitalization, and tone rules specific to this component.
7. **Version and changelog** — breaking changes flagged with migration steps; deprecations carry removal dates.

## Quality checks

- [ ] Figma properties and code props share names
- [ ] Examples cover simple, complex, and misuse cases
- [ ] Keyboard and screen-reader behavior documented
- [ ] Content rules included, not just visuals
- [ ] Changelog and deprecation policy present

## Pitfalls

- Docs that only show a picture and hex codes
- Undocumented required props discovered in code review
- Examples using lorem ipsum
- No owner or update process for docs

## Deliverable

Component docs with anatomy, API table, examples, accessibility notes, and changelog.


## Notes

- Time-box the work and share interim findings early; late perfection helps no decision.
- Write findings in the audience's language, with jargon defined or removed.
- Close the loop: note what changed because of this work, or why nothing did.
