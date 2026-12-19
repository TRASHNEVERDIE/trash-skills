---
name: rag-hybrid-search-tuning
description: Tune hybrid RAG search combining keyword and vector retrieval with reranking and measured recall.
---

# Rag Hybrid Search Tuning

Tune hybrid RAG search combining keyword and vector retrieval with reranking and measured recall.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Vector search misses exact terms, codes, names
- Keyword search misses paraphrases
- Answers miss key docs

## Workflow
1. **Build evaluation queries.** Real user questions with known relevant documents, including exact-term cases.
   - Note the inputs and assumptions used here before moving on.
2. **Measure retrievers separately.** Recall@k for BM25/keyword, vector, and hybrid fusion on same set.
   - Save the evidence for this step where a reviewer can find it.
3. **Tune fusion weights.** Reciprocal rank fusion or weighted scores; optimize recall before generation quality.
   - If this step fails, stop and fix it rather than working around it.
4. **Add reranking.** Cross-encoder rerank top candidates; measure latency cost vs precision gain.
   - Compare the output against the previous step for unexplained jumps.
5. **Fix chunking interaction.** Chunk size/overlap tested with retrieval metrics, not intuition.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Handle filters and freshness.** Metadata filters, permissions, and recency applied before ranking cutoffs.
   - Flag anything surprising here instead of smoothing it over.
7. **Regression-test changes.** Embedding, chunking, or weight changes must beat baseline on eval set.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Recall@k reported per retriever and hybrid.
- [ ] Exact-term queries in eval set.
- [ ] Reranker gain vs latency measured.
- [ ] Permission filters applied pre-ranking.

## Pitfalls
- Tuning by anecdotal queries.
- Vector-only for code/name heavy corpora.
- Reranking tiny candidate pools.
- Ignoring stale document versions.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
