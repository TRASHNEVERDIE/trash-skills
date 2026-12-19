---
name: lead-scoring-model-basics
description: Build a transparent lead-scoring model from fit and engagement signals, validated against actual conversion.
---

# Lead Scoring Model Basics

Build a transparent lead-scoring model from fit and engagement signals, validated against actual conversion.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Sales chases unqualified leads
- Marketing scores are gut feel
- Handoff criteria are disputed

## Workflow
1. **Define conversion event.** Qualified meeting, opportunity, or purchase; pick one primary label.
   - Note the inputs and assumptions used here before moving on.
2. **Separate fit and engagement.** Firmographic/demographic fit vs behaviour signals; score both visibly.
   - Save the evidence for this step where a reviewer can find it.
3. **Use historical outcomes.** Compare signal rates among converted vs not; weight by evidence, not opinion.
   - If this step fails, stop and fix it rather than working around it.
4. **Keep it interpretable.** Points table sales can explain; cap any single signal's dominance.
   - Compare the output against the previous step for unexplained jumps.
5. **Set thresholds with capacity.** Score bands matched to sales capacity and follow-up SLA.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Validate on holdout.** Score last quarter's leads blind; check conversion by band monotonicity.
   - Flag anything surprising here instead of smoothing it over.
7. **Recalibrate quarterly.** Signals decay as market/campaigns change; review weights with sales.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Conversion rises monotonically by score band.
- [ ] Sales can explain any lead's score.
- [ ] Thresholds match follow-up capacity.
- [ ] Holdout validation documented.

## Pitfalls
- Scoring on signals recorded after conversion (leakage).
- Letting one ebook download equal buying intent.
- Never recalibrating as campaigns change.
- Optimizing score volume over conversion.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
