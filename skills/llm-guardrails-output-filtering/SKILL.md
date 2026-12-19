---
name: llm-guardrails-output-filtering
description: Add LLM output guardrails for policy, format, PII, and brand safety with measured false-positive rates.
---

# Llm Guardrails Output Filtering

Add LLM output guardrails for policy, format, PII, and brand safety with measured false-positive rates.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Generated text reaches customers
- Outputs occasionally violate policy or leak data
- Filters block good content

## Workflow
1. **Define policy categories.** Disallowed content, PII, medical/legal advice limits, brand rules with examples.
   - Note the inputs and assumptions used here before moving on.
2. **Layer checks.** Input screening, generation constraints, output classifiers/regex, human review for high stakes.
   - Save the evidence for this step where a reviewer can find it.
3. **Redact PII.** Detect emails, phones, IDs, secrets in inputs/outputs; mask before logging or display.
   - If this step fails, stop and fix it rather than working around it.
4. **Choose action per severity.** Block, rewrite, hedge, or escalate; not every flag deserves hard refusal.
   - Compare the output against the previous step for unexplained jumps.
5. **Measure both errors.** False positives on legitimate traffic sampled alongside caught violations.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Test adversarial prompts.** Jailbreaks, encoded requests, indirect instructions in regression suite.
   - Flag anything surprising here instead of smoothing it over.
7. **Review and update policy.** New failure modes added as tests; guardrail versions logged per response.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] False-positive rate measured.
- [ ] PII redacted before logging.
- [ ] Severity-based actions defined.
- [ ] Adversarial suite in regression.

## Pitfalls
- Keyword blocklists alone.
- Logging raw PII in guardrail logs.
- Blocking without user explanation path.
- Guardrails never tested on legit traffic.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
