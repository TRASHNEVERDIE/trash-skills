---
name: elasticsearch-mapping-design
description: Design Elasticsearch/OpenSearch mappings with correct field types, analyzers, and shard sizing.
---

# Elasticsearch Mapping Design

Design Elasticsearch/OpenSearch mappings with correct field types, analyzers, and shard sizing.

## When to use

- Search relevance is poor or mappings conflict on ingest.
- Creating a new index for logs or product search.

## Workflow

1. Separate keyword fields (filters, aggregations, exact match) from text fields (full-text); use multi-fields when both are needed.
2. Choose analyzers deliberately: language, edge n-grams for autocomplete, normalizer for case-insensitive keyword.
3. Disable dynamic mapping or set strict in production so stray fields do not explode field count.
4. Size shards by data volume (aim tens of GB per shard) and replica count by availability, not guesswork.
5. Use index templates and aliases so reindexing to a new mapping is a alias swap, not downtime.
6. Test relevance with real queries and check _analyze output before launch.

## Example

```text
PUT /products {"mappings":{"properties":{"sku":{"type":"keyword"},"title":{"type":"text","fields":{"raw":{"type":"keyword"}}}}}}
```

## Quality checks

- [ ] Keyword vs text intentional per field.
- [ ] Dynamic mapping controlled.
- [ ] Alias-based reindex path ready.
- [ ] Analyzer verified with _analyze.

## Pitfalls

- Mapping everything as text and aggregating on it.
- One shard per day forever creating shard sprawl.
- Changing mapping in place expecting existing docs to update.
- Date fields ingested as strings.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
