---
name: embedding-model-selection-guide
description: Select embedding models by domain fit, language, dimension cost, and measured retrieval quality.
---

# Embedding Model Selection Guide

Select embedding models by domain fit, language, dimension cost, and measured retrieval quality.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Choosing embeddings for search/rag
- Vendor claims conflict
- Switching later means re-indexing everything

## Workflow
1. **Define retrieval task.** Semantic search, clustering, classification, dedupe; requirements differ.
   - Note the inputs and assumptions used here before moving on.
2. **Build domain eval set.** Queries with relevant docs from your corpus, languages, and terminology.
   - Save the evidence for this step where a reviewer can find it.
3. **Benchmark candidates.** Recall@k, MRR, latency, dimension/storage cost on your eval, not public leaderboards alone.
   - If this step fails, stop and fix it rather than working around it.
4. **Check language and domain.** Multilingual quality, code, legal/medical terms tested explicitly.
   - Compare the output against the previous step for unexplained jumps.
5. **Consider operational fit.** API vs self-host, rate limits, data residency, price at corpus scale.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Plan migration.** Version embeddings, dual-index during switch, re-embed budget and downtime.
   - Flag anything surprising here instead of smoothing it over.
7. **Monitor drift.** Query/document distribution shifts; periodic re-benchmark against challengers.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Selection based on own-corpus eval.
- [ ] Total cost includes storage and re-indexing.
- [ ] Language/domain cases tested.
- [ ] Migration path documented.

## Pitfalls
- Picking by leaderboard rank alone.
- Ignoring dimension storage cost at scale.
- Mixing embedding versions in one index.
- No eval set before committing.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
