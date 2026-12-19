---
name: named-entity-extraction-documents
description: Extract named entities from documents with type definitions, normalization, and precision-focused validation.
---

# Named Entity Extraction Documents

Extract named entities from documents with type definitions, normalization, and precision-focused validation.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Contracts, reports, or news need people, organizations, dates, amounts pulled into structured form

## Workflow
1. **Define entity types.** Person, organization, location, date, money, product; boundaries and nested entities ruled.
   - Note the inputs and assumptions used here before moving on.
2. **Build gold sample.** Hand-annotate representative documents including hard cases and OCR noise if present.
   - Save the evidence for this step where a reviewer can find it.
3. **Choose approach.** Rules/regex for structured types (dates, amounts), model for names; combine with precedence.
   - If this step fails, stop and fix it rather than working around it.
4. **Normalize values.** Dates to ISO, amounts with currency, organizations to canonical IDs where possible.
   - Compare the output against the previous step for unexplained jumps.
5. **Resolve coreference lightly.** Link pronouns/short forms only where downstream use requires it; mark uncertain links.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Measure precision/recall per type.** Errors differ by type; tune thresholds to use case cost.
   - Flag anything surprising here instead of smoothing it over.
7. **Human-review high stakes.** Entities feeding payments, legal, or compliance get verification queue.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Per-type precision/recall reported.
- [ ] Dates/amounts normalized consistently.
- [ ] Gold sample includes hard cases.
- [ ] High-stakes entities human-verified.

## Pitfalls
- One overall accuracy hiding weak type.
- Extracting without normalization.
- Model hallucinating entities not in text.
- No gold sample, tuning by anecdote.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
