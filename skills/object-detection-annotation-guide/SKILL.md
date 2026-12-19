---
name: object-detection-annotation-guide
description: Write object-detection annotation guidelines covering box tightness, occlusion, small objects, and quality review.
---

# Object Detection Annotation Guide

Write object-detection annotation guidelines covering box tightness, occlusion, small objects, and quality review.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Annotators box inconsistently
- Model learns loose boxes
- Edge cases stall labelling

## Workflow
1. **Define object classes.** Visual examples of include/exclude, part vs whole object rules.
   - Note the inputs and assumptions used here before moving on.
2. **Set box rules.** Tight to visible extent or estimated full extent; pick one, illustrate both errors.
   - Save the evidence for this step where a reviewer can find it.
3. **Rule edge cases.** Occluded, truncated at image edge, crowds, reflections, tiny objects: annotate or ignore, consistently.
   - If this step fails, stop and fix it rather than working around it.
4. **Mark ignore regions.** Areas too ambiguous to label but must not count as negatives.
   - Compare the output against the previous step for unexplained jumps.
5. **Train annotators with quiz.** Gold-standard set must be passed before production labelling.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Review with IoU checks.** Second annotator on sample; agreement by IoU threshold per class.
   - Flag anything surprising here instead of smoothing it over.
7. **Feed errors back.** Model false positives/negatives reviewed for guideline gaps, update guide version.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Annotators pass gold-standard quiz.
- [ ] IoU agreement measured per class.
- [ ] Edge-case rules illustrated.
- [ ] Guide version recorded with dataset.

## Pitfalls
- Loose boxes teaching poor localization.
- Inconsistent occlusion handling.
- Unlabelled objects counted as background.
- Guidelines changed without relabelling.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
