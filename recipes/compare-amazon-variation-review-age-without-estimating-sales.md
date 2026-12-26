# Compare Amazon variation review age without turning reviews into sales

A shirt listed in black for two years and green for two months can accumulate very different review totals. Neither a family-level best sellers rank nor a large accumulated count establishes today's demand for a particular color. Before ordering stock, separate age, review-sharing scope, recent observations and actual sales evidence.

## What the metrics measure

- [Amazon's BSR explanation](https://sell.amazon.com/blog/amazon-best-sellers-rank) discusses rank within a category, not a universal units-per-month conversion. Preserve the category and time alongside the rank.
- Amazon's [review-sharing guidelines](https://sellercentral.amazon.com/help/hub/reference/external/G74DLBUEHT5GY88C?locale=en-US) and [2026 announcement](https://sellercentral.amazon.com/seller-forums/discussions/t/fef7b571-4f06-4f5b-bc5f-d74d49dcab6f) explain that minor non-functional differences may share reviews. A displayed count may therefore describe a shared family, and changes to review-sharing eligibility can change what is displayed.
- A public sample of reviews is not a census. Even a complete set of newly posted reviews would not establish units sold without evidence about review propensity, timing and the population being measured.

## A fictional observation table

Assume two authorized product-page observations, same marketplace, category and date, with known distinct child ASINs.

| Field | Black | Green |
| --- | ---: | ---: |
| Independently confirmed listing age (days) | 730 | 60 |
| Displayed rating count | 400 | 40 |
| Variant-identifiable sample rows in last 30 days | 2 | 5 |
| Shared-family rating count (if displayed instead) | 440 | 440 |

The first case says 400 versus 40 lifetime displayed ratings; it does not say black sells ten times as fast today. Under the shared-count scenario, 440 + 440 = 880 counts the same underlying family twice. If the public result does not establish scope, don't assign that family count to either child.

The two and five recent rows are only the rows you observed and could identify, **not** total new reviews or sales. For example, a page with 10 sampled rows might contain five green, two black, and three with missing variant. Record the three as unknown rather than assigning them in proportion to the seven known rows. Different selection of helpful reviews, language and page versions can change the sample independently of demand. Even with verified launch dates, dividing lifetime ratings by listing age is not a substitute for comparable recent sales.

## Build a short sourcing comparison

1. Fix marketplace, seller context, date/time, exact child ASIN, category, displayed variant and price. Verify parent relationship separately where you have reliable evidence.
2. Separate observed totals from individual sampled rows. Retain the actual review date, stated variant when present, and how the page was sampled; record the unknown and missing groups. Do not treat the selected page color as the variation purchased by every reviewer.
3. Compare same-window observations over multiple dates. Avoid double-counting a repeated review or a shared rating pool; if identity is uncertain, keep the observation in its own scope rather than manufacture unique review IDs.
4. Ask for authorized child-level sales, returns and inventory data before buying significant quantity. Include holding cost, replenishment lead time, actual contribution margin, and cash tied up. Do not infer competitor stock or a restocking schedule from these review observations.

[TubeText Amazon Product Search](https://apify.com/tubetext/amazon-product-search-scraper) documents keyword/ASIN searches, price, rating count and public bought-past-month signal; optional details can include category-specific BSR and a bounded top-review sample with date and variant when the page exposes them. It does not document a complete historical child-ASIN sales ledger, complete review history, inventory quantities or restock velocity. Preserve missing fields, and do not convert a public rounded/bounded sales badge into exact units per month.

Check the [current pricing](https://apify.com/tubetext/amazon-product-search-scraper/pricing) before comparing multiple detail snapshots: product, detail and Actor Start events can contribute. Use authorized private seller data for actual sales and margin; public observations are a shortlist, not a buy recommendation.

This is a static example, not a live scrape or analysis of a real listing. No demand, profitability or stock availability is verified by its numbers.

*TubeText Labs — December 2026.*
