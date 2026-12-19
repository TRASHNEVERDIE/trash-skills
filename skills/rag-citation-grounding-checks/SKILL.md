---
name: rag-citation-grounding-checks
description: Check RAG answers for citation grounding so every claim traces to retrieved passages.
---

# Rag Citation Grounding Checks

Check RAG answers for citation grounding so every claim traces to retrieved passages.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- A rag chatbot answers confidently
- Citations may not support claims
- Trust and compliance need proof

## Workflow
1. **Require claim-level citations.** Each factual sentence cites passage IDs, not one citation per paragraph.
   - Note the inputs and assumptions used here before moving on.
2. **Verify support automatically.** Entailment or judge model checks claim vs cited passage; flag unsupported.
   - Save the evidence for this step where a reviewer can find it.
3. **Sample human audits.** Reviewers label supported/partial/unsupported on random answers weekly.
   - If this step fails, stop and fix it rather than working around it.
4. **Handle no-answer cases.** When retrieval lacks evidence, answer must say so instead of filling gaps.
   - Compare the output against the previous step for unexplained jumps.
5. **Expose sources to users.** Link citations to documents with titles/dates; stale sources labelled.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Track grounding metrics.** Unsupported-claim rate by topic; regressions block prompt/index changes.
   - Flag anything surprising here instead of smoothing it over.
7. **Fix at the right layer.** Unsupported claims traced to retrieval misses, chunking, or generation ignoring context.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Unsupported-claim rate measured and trended.
- [ ] No-evidence questions get refusal/hedge.
- [ ] Citations resolve to real passages.
- [ ] Human audit sample maintained.

## Pitfalls
- Citations that merely look plausible.
- Judging grounding only by answer fluency.
- One citation covering many claims.
- Hiding source dates from users.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
