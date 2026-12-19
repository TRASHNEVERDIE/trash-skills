---
name: agent-evaluation-test-suites
description: Build agent evaluation suites with task scenarios, graders, and regression tracking across model or prompt changes.
---

# Agent Evaluation Test Suites

Build agent evaluation suites with task scenarios, graders, and regression tracking across model or prompt changes.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Agent behaviour changes with each prompt tweak
- Demos pass, production fails
- Quality is anecdotal

## Workflow
1. **Collect real tasks.** Scenarios from production/support logs, including failures and edge cases.
   - Note the inputs and assumptions used here before moving on.
2. **Define success per task.** Outcome checks (state changed correctly) plus process constraints (tools, cost, steps).
   - Save the evidence for this step where a reviewer can find it.
3. **Grade deterministically first.** Assertions on outputs/actions where possible; LLM judges only for fuzzy quality, calibrated vs humans.
   - If this step fails, stop and fix it rather than working around it.
4. **Include adversarial cases.** Injection, ambiguous requests, missing data, tool failures.
   - Compare the output against the previous step for unexplained jumps.
5. **Run on every change.** Prompt, model, tool changes trigger suite; compare vs baseline with pass-rate deltas.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Track cost and latency.** Quality gains weighed against token spend and response time per task.
   - Flag anything surprising here instead of smoothing it over.
7. **Grow suite from incidents.** Every production failure becomes a regression scenario.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Suite covers failures and edge cases.
- [ ] Graders calibrated against human labels.
- [ ] Changes compared to baseline.
- [ ] Cost/latency tracked per task.

## Pitfalls
- Evaluating only happy-path demos.
- LLM judge uncalibrated.
- Pass rate without failure inspection.
- Suite never updated from incidents.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
