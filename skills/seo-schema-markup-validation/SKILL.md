---
name: seo-schema-markup-validation
description: Add and validate structured data for products, FAQs, and local business pages so rich results reflect what is visibly on the page.
---

# Seo Schema Markup Validation

Add and validate structured data for products, FAQs, and local business pages so rich results reflect what is visibly on the page.
Work from real numbers and real buyer behaviour, and keep every claim
you publish provable from the product, price, or policy behind it.

## When to use

- Product or FAQ pages lack rich-result eligibility despite having the data on-page.
- Search Console reports structured-data errors or warnings.
- Markup must mirror visible content; never mark up reviews, prices, or FAQs users cannot see.

## Workflow

1. Inventory page types and map each to one primary schema type: Product, FAQPage, LocalBusiness, Article, or BreadcrumbList.
2. For Product, include name, image, description, SKU, brand, and offers with price, currency, and availability matching the page.
3. Add review markup only from genuine on-page reviews with real counts; never invent aggregate ratings.
4. Generate JSON-LD from the same data source that renders the page so prices cannot drift apart.
5. Validate with a rich-results test and schema validator on staging before release.
6. Check Search Console enhancement reports weekly for new errors after deploys or price changes.
7. Remove markup for discontinued products or expired offers promptly instead of leaving stale availability.
8. Document the schema map so future templates inherit the same fields.

## Quality checks

- Every marked-up fact is visible on the rendered page.
- Price and availability come from the live data source.
- Validation passes on staging before production release.
- Enhancement reports reviewed after each deploy.

## Pitfalls

- Marking up hidden FAQ text written only for search engines.
- Copying a competitor's schema with their brand or ratings.
- Leaving in-stock markup on sold-out products.
- Stacking multiple conflicting primary types on one page.

## Deliverables

- Page-type to schema map.
- JSON-LD templates per type.
- Validation test results.
- Weekly enhancement-report check.
