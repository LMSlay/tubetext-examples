# Keep Amazon Search Query event shares separate from within-ASIN rates

When comparing keyword opportunities, the same visible search listing position can lead to different customer behavior. Public product observations and account-authorized Search Query Performance (SQP) reports are complementary, not interchangeable.

## Check the metric denominator

Amazon's [Brand Analytics overview](https://sell.amazon.com/blog/brand-analytics) distinguishes query volume and each stage of search activity. Its [official SQP report schema](https://github.com/amzn/selling-partner-api-models/blob/main/schemas/reports/sellingPartnerSearchQueryPerformanceReport.json) distinguishes the counts for all ASINs for the query from counts for an individual ASIN. For query-level rate fields such as total click and purchase rate, the schema specifies query volume as the denominator. The corresponding ASIN share fields use the total for that same event. A ratio you calculate yourself from an ASIN's clicks and impressions is yet another metric.

Do not rename these fields as if they were equivalent. In particular, a search-result impression count need not equal the number of search events. And purchase observations are not profit, unique buyers or a guarantee of incremental sales.

## Synthetic example for a single query, period and marketplace

Assume 1,000 searches for this keyword and the following hypothetical report values:

| Event | All ASINs | ASIN A | ASIN B |
|---|---:|---:|---:|
| Impressions | 10,000 | 800 | 1,000 |
| Clicks | 500 | 40 | 60 |
| Purchases | 50 | 5 | 10 |

For A:

- Impression share: 800 / 10,000 = 8%.
- Click share: 40 / 500 = 8%.
- Purchase share: 5 / 50 = 10%.
- Calculated clicks per ASIN impression: 40 / 800 = 5%.
- Calculated purchases per ASIN click: 5 / 40 = 12.5%.

For B the corresponding shares are 10%, 12%, 20%; the computed within-ASIN ratios are 6% and approximately 16.67%.

The query-level total click rate for this example is 500 / 1,000 = 50%, using the schema's query-volume denominator. A different calculated ratio, 500 / 10,000 = 5%, counts clicks relative to impressions. Both are arithmetically valid, but they convey different things.

If the export has rows for both ASINs, the all-ASIN query counts may repeat. Do not add the two repeated values of 500 to claim 1,000 market clicks. Confirm the same market, query, date range, account/report scope and event definition before treating the repeated total as one denominator; disagreement is a reconciliation issue. A selected subset of ASIN rows is not the whole market.

For missing or zero denominator values, mark the ratio unavailable, not zero performance. Avoid mixing brand-view and single-ASIN reports, different periods, advertising metrics or rounded public sales signals.

## Practical sourcing worksheet

Keep authorized query and ASIN counts in one table, and public listing observations (ASIN, market, variant, condition, observed price, delivery information, search context, observation time) separately. Use the combined context to formulate a human-review question: is the candidate discovered less, clicked less or purchased less than your other comparable products? Account-specific traffic, costs, returns and revenue remain needed to calculate profitability.

[TubeText Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper) documents public listing observations and optional product details. Its [output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) does not establish access to Brand Registry reporting or private query event counts. Do not infer these from product-card rank, visible review count or a public price. This is a static arithmetic example, with no seller account, live product run or API report request.

References checked 2026-12-29: [Amazon Brand Analytics](https://sell.amazon.com/tools/amazon-brand-analytics), [Amazon official SQP report model](https://github.com/amzn/selling-partner-api-models/blob/main/schemas/reports/sellingPartnerSearchQueryPerformanceReport.json).
