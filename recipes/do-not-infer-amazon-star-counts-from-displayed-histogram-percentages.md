# Do not infer Amazon star counts from displayed histogram percentages

A product's displayed one-star percentage can increase without exposing the actual number of one-star submissions. Do not turn the percentage into an exact count of new complaints.

Amazon's [seller guidance](https://sell.amazon.com/blog/customer-review-insights) explains that its overall rating uses a model that considers factors such as recency and verified purchase status. In a [seller support discussion about rating percentages](https://sellercentral.amazon.com/seller-forums/discussions/t/3717d5f4-7fff-4bbb-abc1-3dc903f9bea9), an Amazon representative explains that the percentage breakdown may also differ from a simple count-based calculation.

## What to store

- Confirm the ASIN, marketplace, selected variant and displayed ratings scope for each observation.
- Store the displayed rating count, headline star rating, each displayed histogram percentage and capture time as separate fields.
- Preserve missing percentage buckets as unknown; do not replace them with zeros. Keep the rating count separate from the number of readable review texts.
- Report percentage-point movements in the displayed shares only when the source scopes are comparable. Do not multiply the share by the rating count to reconstruct exact star counts or interpret a delta as a number of new reviews.

## Example (fictional snapshots)

| Observation | Displayed rating count | Displayed one-star share | Headline rating |
| --- | ---: | ---: | ---: |
| A | 200 | 8% | 4.3 |
| B | 220 | 10% | 4.2 |
| C | 230 | unavailable | 4.2 |

If A and B have the same source scope, the visible count rose by 20 and the displayed one-star share rose by 2 percentage points. The arithmetic products 200 × 8% and 220 × 10% are 16 and 22, but the difference of 6 is **not** an observed count of new one-star ratings. The platform's weighting, precision, source changes or review removals can affect the observations. C cannot be used to calculate a one-star-share change. A change in displayed review totals is not automatically a count of new purchasers.

If you actually need counts by star, use a source that supplies verified raw counts of the same population. Do not invent them from the histogram.

## Use with TubeText

The [Amazon Product Search Scraper output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) documents separate nullable `rating`, `reviewCount` and `ratingHistogram` percentage fields, plus optional `topReviews` from product details when present. The histogram is not a raw count table; the top reviews are a bounded visible sample. Use the [rating-count versus written-review coverage checklist](amazon-rating-count-vs-written-review-coverage.md) for text analysis. This static example did not retrieve any live product or run the Actor.
