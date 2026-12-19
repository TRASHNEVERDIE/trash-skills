---
name: text-clustering-topic-discovery
description: Discover topics in large text collections with embeddings or TF-IDF clustering, then label and validate clusters manually.
---

# Text Clustering Topic Discovery

Discover topics in large text collections with embeddings or TF-IDF clustering, then label and validate clusters manually.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Thousands of tickets or reviews need themes
- Manual reading is too slow
- Categories must emerge

## Workflow
1. **Prepare corpus.** Deduplicate, strip boilerplate/signatures, detect language, fix unit.
   - Note the inputs and assumptions used here before moving on.
2. **Choose representation.** TF-IDF for keywords or embeddings for semantics; note cost/language.
   - Save the evidence for this step where a reviewer can find it.
3. **Cluster across k.** Several counts/settings; compare coherence and size balance.
   - If this step fails, stop and fix it rather than working around it.
4. **Label from evidence.** Top terms plus representative and borderline documents read.
   - Compare the output against the previous step for unexplained jumps.
5. **Validate stability.** Different seed/sample; unstable clusters must not drive decisions.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Quantify and trend.** Sizes over time and segment, example documents linked.
   - Flag anything surprising here instead of smoothing it over.
7. **Operationalize.** Stable clusters become routing/product actions with owners; re-cluster as language drifts.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Labels verified by reading documents.
- [ ] Stability tested across seeds/samples.
- [ ] Boilerplate is not its own topic.
- [ ] Sizes and examples per theme.

## Pitfalls
- Trusting top keywords unread.
- Choosing k from one nice chart.
- Mixed languages unhandled.
- Clusters as ground-truth reporting.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
