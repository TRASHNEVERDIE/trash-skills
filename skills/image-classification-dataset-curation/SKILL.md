---
name: image-classification-dataset-curation
description: Curate image classification datasets with balanced classes, deduplication, split hygiene, and label audits.
---

# Image Classification Dataset Curation

Curate image classification datasets with balanced classes, deduplication, split hygiene, and label audits.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- A classifier trains on scraped images
- Accuracy looks great offline, fails in production
- Labels are noisy

## Workflow
1. **Define classes precisely.** Written inclusion/exclusion per class with example images; ambiguous cases ruled.
   - Note the inputs and assumptions used here before moving on.
2. **Collect representatively.** Match production conditions: lighting, angle, device, background diversity.
   - Save the evidence for this step where a reviewer can find it.
3. **Deduplicate near-identical.** Perceptual hashing removes burst shots leaking across splits.
   - If this step fails, stop and fix it rather than working around it.
4. **Balance with intent.** Report class counts; collect more minority examples before synthetic tricks.
   - Compare the output against the previous step for unexplained jumps.
5. **Split by source/group.** Same subject/session/location stays in one split to prevent leakage.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Audit labels.** Double-label a sample; measure agreement; fix systematic confusions in guidelines.
   - Flag anything surprising here instead of smoothing it over.
7. **Version the dataset.** Freeze splits and manifest with hashes; experiments cite dataset version.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] No near-duplicates across splits.
- [ ] Label agreement measured on sample.
- [ ] Class distribution reported.
- [ ] Dataset version cited in results.

## Pitfalls
- Random splits leaking same subject.
- Scraped images unlike production.
- Balancing by duplicating minority images.
- Silent label fixes without version bump.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
