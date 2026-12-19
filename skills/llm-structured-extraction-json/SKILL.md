---
name: llm-structured-extraction-json
description: Use LLMs for structured JSON extraction with schemas, validation, retries, and fallback rules.
---

# Llm Structured Extraction Json

Use LLMs for structured JSON extraction with schemas, validation, retries, and fallback rules.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Unstructured text must become database-ready json
- Model output breaks parsers
- Fields go missing

## Workflow
1. **Define strict schema.** Field names, types, enums, required vs nullable; examples of valid output.
   - Note the inputs and assumptions used here before moving on.
2. **Ground in source text.** Instruct extract-only, null when absent; forbid inference beyond text.
   - Save the evidence for this step where a reviewer can find it.
3. **Use structured output mode.** JSON schema/tool calling where available instead of parsing prose.
   - If this step fails, stop and fix it rather than working around it.
4. **Validate programmatically.** Schema validation, type coercion rules, range and enum checks on every response.
   - Compare the output against the previous step for unexplained jumps.
5. **Retry with error feedback.** Send validation errors back for correction, capped attempts, then fallback queue.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Measure field accuracy.** Gold set scoring per field; watch enum drift and hallucinated values.
   - Flag anything surprising here instead of smoothing it over.
7. **Version prompts and schema.** Changes tested against gold set before deployment.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Every output passes schema validation.
- [ ] Absent fields are null, not invented.
- [ ] Field accuracy measured on gold set.
- [ ] Retries capped with human fallback.

## Pitfalls
- Regex-parsing free-form prose.
- Accepting plausible but unsourced values.
- Schema changes without regression tests.
- Infinite retry loops on bad input.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
