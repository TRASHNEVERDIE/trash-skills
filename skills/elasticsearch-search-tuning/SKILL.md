---
name: elasticsearch-search-tuning
description: Tune Elasticsearch mappings, analyzers, relevance scoring, and shard sizing for real search quality.
---

# Elasticsearch Search Tuning

Tune Elasticsearch mappings, analyzers, relevance scoring, and shard sizing for real search quality.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Search results feel irrelevant.
- Mappings were guessed by dynamic defaults.
- Aggregations are slow or wrong.
- Index size and shards are unbalanced.

## Workflow

1. **Design mappings explicitly.** Keyword versus text chosen per field on purpose.
2. **Build analyzers per language.** Stemming, synonyms, and edge n-grams where needed.
3. **Score with intent.** Boosts, function score, and decay tuned against judged queries.
4. **Keep a relevance test set.** Known queries with expected top results, checked per change.
5. **Size shards by data.** Tens of gigabytes per shard, replicas for availability.
6. **Use aliases for reindexing.** Zero-downtime mapping changes via alias swap.
7. **Monitor slow logs.** Query shapes that hurt get redesigned, not just scaled.

## Example

```json
{ "query": { "multi_match": {
  "query": "running shoes",
  "fields": ["title^3", "description"],
  "fuzziness": "AUTO" } } }
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Dynamic mapping letting strings become text everywhere.
- Relevance tuned by gut feel without test queries.
- Too many tiny shards per index.
- Deep pagination with from and size.
- Updating documents like a relational database.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
