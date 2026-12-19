---
name: seo-multilingual-hreflang-audit
description: Audit hreflang tags across language and region versions so search engines serve the right locale without duplicate-content confusion.
---

# Seo Multilingual Hreflang Audit

Audit hreflang tags across language and region versions so search engines serve the right locale without duplicate-content confusion.
Work from real numbers and real buyer behaviour, and keep every claim
you publish provable from the product, price, or policy behind it.

## When to use

- International pages rank in the wrong country or language version.
- Hreflang errors appear in Search Console or crawl reports.
- Hreflang signals alternates; it does not replace genuine translation and local pricing.

## Workflow

1. Inventory all locale versions per page template and confirm each has a self-referencing hreflang tag.
2. Verify return tags: if page A lists B as alternate, B must list A with the same language codes.
3. Check language-region codes are valid, for example id-ID or en-SG, not invented combinations.
4. Ensure canonical tags point to the same locale version, never cross-canonicalising locales together.
5. Add an x-default for the fallback version where a global or language-selector page exists.
6. Confirm hreflang URLs return 200, are indexable, and match sitemap entries exactly.
7. Spot-check geo-targeting: currency, shipping, and contact details match each locale's promise.
8. Automate a monthly crawl check for missing return tags after new locales or templates ship.

## Quality checks

- Every locale page self-references and returns tags.
- Language-region codes valid and consistent.
- Canonicals stay within the same locale.
- Hreflang URLs are live, indexable, and in sitemaps.

## Pitfalls

- Machine-translating pages without local review.
- Using hreflang to point to pages that redirect.
- Forgetting new product templates in the hreflang set.
- Blocking locale pages in robots while listing them as alternates.

## Deliverables

- Locale inventory per template.
- Return-tag error list.
- Canonical and x-default rules.
- Monthly hreflang crawl check.
