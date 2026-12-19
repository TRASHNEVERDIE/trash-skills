---
name: figma-dev-mode-handoff
description: Prepare Figma files for Dev Mode handoff so engineers get specs, tokens, and assets without designer archaeology.
---

# Figma Dev Mode Handoff

Prepare Figma files for Dev Mode handoff so engineers get specs, tokens, and assets without designer archaeology.

## When to use

- Handing designs to engineering for build
- Developers keep asking for spacing, states, or asset exports
- Design QA finds drift between file and implementation

## Workflow

1. **Organize pages and sections** — ready-for-dev section clearly marked; archive explorations away from build specs.
2. **Name layers semantically** — component and token names match code vocabulary; no 'Frame 482' in handoff frames.
3. **Annotate behavior, not pixels** — interactions, breakpoints, edge cases, and content rules Dev Mode cannot infer.
4. **Link tokens and components** — variables and library components used throughout so Dev Mode shows token names, not raw hex.
5. **Mark assets for export** — icons and images flagged with correct format/scale; SVGs cleaned of stray masks.
6. **Specify responsive rules** — what reflows, truncates, or hides at each breakpoint, with min/max widths.
7. **Run a handoff walkthrough** — 30 minutes with engineers walking flows and states; log questions as annotations in the file.

## Quality checks

- [ ] Ready-for-dev scope is unambiguous
- [ ] Tokens/components used instead of raw values
- [ ] Behavior and edge cases are annotated
- [ ] Assets export cleanly at needed scales
- [ ] Responsive behavior is specified per breakpoint

## Pitfalls

- Handoff via screenshots in chat
- Detached instances hiding token usage
- States existing only in the designer's head
- File so messy engineers build from memory

## Deliverable

A Dev-Mode-ready file: organized sections, annotations, export-ready assets, and a question log.


## Notes

- Separate observation, interpretation, and recommendation in every artifact.
- Adapt depth to risk: high-stakes, irreversible decisions deserve the full method.
- Version artifacts with dates so teams know which guidance is current.
