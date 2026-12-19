---
name: seo-log-file-crawl-waste-audit
description: Audit server logs to find crawl waste on parameter, faceted, and dead URLs so search engines spend budget on pages that matter.
---

# Seo Log File Crawl Waste Audit

Audit server logs to find crawl waste on parameter, faceted, and dead URLs so search engines spend budget on pages that matter.
Work from real numbers and real buyer behaviour, and keep every claim
you publish provable from the product, price, or policy behind it.

## When to use

- A large site sees slow indexing of new products while bots crawl junk URLs.
- Faceted navigation or session parameters generate endless URL combinations.
- Use your own server logs only; respect robots rules and do not scrape competitors.

## Workflow

1. Collect 14 to 30 days of access logs and filter verified search-engine bot user agents, confirming IPs where possible.
2. Group crawled URLs by pattern: product, category, facet parameters, search pages, pagination, and 404s.
3. Compute crawl share per pattern and compare with each pattern's share of revenue or strategic value.
4. Identify parameter combinations that add no unique content, such as sort orders and tracking tags.
5. Block or canonicalise waste patterns in order of crawl share, starting with the single biggest offender.
6. Fix internal links that point bots into waste patterns, especially footer and filter links with parameters.
7. Ensure important new pages are linked from crawled hub pages and listed in sitemaps with honest lastmod dates.
8. Re-measure crawl share after two weeks and confirm product-page crawl frequency improved.

## Quality checks

- Bot traffic verified, not assumed from user agent alone.
- Crawl share quantified per URL pattern.
- Biggest waste pattern fixed first, one change at a time.
- Post-fix logs confirm reallocation to valuable pages.

## Pitfalls

- Blocking parameters that carry real content differences.
- Trusting fake bot user agents in raw logs.
- Changing robots, canonicals, and links all at once with no measurement.
- Putting non-canonical or noindex URLs in sitemaps.

## Deliverables

- Crawl share by URL pattern table.
- Waste pattern fix list in priority order.
- Internal link cleanup list.
- Before-and-after crawl comparison.
