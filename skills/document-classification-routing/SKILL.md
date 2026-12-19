---
name: document-classification-routing
description: Classify and route incoming documents to teams or workflows with confidence thresholds and feedback loops.
---

# Document Classification Routing

Classify and route incoming documents to teams or workflows with confidence thresholds and feedback loops.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Documents arrive in a shared inbox/folder
- Manual sorting delays work
- Misroutes cause rework

## Workflow
1. **Define routing taxonomy.** Categories mapped to owning team/workflow, with examples and exclusions.
   - Note the inputs and assumptions used here before moving on.
2. **Build labelled set.** Historical documents with confirmed routes; balance rare but critical categories.
   - Save the evidence for this step where a reviewer can find it.
3. **Extract features.** Text, sender, form fields, metadata; OCR quality checked for scans.
   - If this step fails, stop and fix it rather than working around it.
4. **Set confidence thresholds.** Auto-route high confidence; human queue below threshold or for sensitive types.
   - Compare the output against the previous step for unexplained jumps.
5. **Handle multi-topic documents.** Primary route plus copies/tags where two teams must act.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Log routing decisions.** Category, confidence, model/rule version for audit and dispute.
   - Flag anything surprising here instead of smoothing it over.
7. **Learn from corrections.** Misroutes reviewed weekly; retrain or adjust rules; track accuracy by category.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Accuracy reported per category.
- [ ] Low-confidence documents human-routed.
- [ ] Corrections feed retraining.
- [ ] Sensitive types never auto-routed blindly.

## Pitfalls
- Taxonomy categories overlapping undefined.
- Auto-routing everything for speed.
- Rare critical category never tested.
- No audit log of routing decisions.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
