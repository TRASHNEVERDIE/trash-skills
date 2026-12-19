---
name: vector-database-index-maintenance
description: Maintain vector indexes with versioning, deletion handling, compaction, and recall monitoring as data changes.
---

# Vector Database Index Maintenance

Maintain vector indexes with versioning, deletion handling, compaction, and recall monitoring as data changes.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Rag corpus updates daily
- Deleted docs still surface
- Recall degrades as index grows

## Workflow
1. **Version embeddings.** Index metadata records model, chunking, schema version per vector.
   - Note the inputs and assumptions used here before moving on.
2. **Handle updates/deletes.** Upsert changed docs, hard-delete removed ones, verify deleted IDs unsearchable.
   - Save the evidence for this step where a reviewer can find it.
3. **Monitor recall.** Probe queries with known answers run on schedule; alert on recall drop.
   - If this step fails, stop and fix it rather than working around it.
4. **Tune index parameters.** HNSW/IVF settings balanced recall vs latency/memory at current scale, retested as data grows.
   - Compare the output against the previous step for unexplained jumps.
5. **Compact and rebuild.** Periodic rebuild clears tombstones; schedule during low traffic with rollback index.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Enforce access control.** Metadata filters for permissions tested so restricted docs never leak via similarity.
   - Flag anything surprising here instead of smoothing it over.
7. **Track index health.** Vector count vs source count reconciliation, stale-document report.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Deleted documents provably unsearchable.
- [ ] Recall probes run on schedule.
- [ ] Index/source counts reconcile.
- [ ] Permission filters tested.

## Pitfalls
- Updating text but not embeddings.
- Tombstones accumulating forever.
- Tuning index once at small scale.
- Similarity search bypassing permissions.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
