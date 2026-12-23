# Separate Amazon search-position share from actual click concentration

When researching a product niche, the number of visible rival listings is useful for constructing a competitor shortlist. It does not show which products customers click, and it cannot establish that an opportunity is easy or profitable.

*TubeText Labs. AI-written static example checked against public documentation on 23 December 2026. No live Amazon search, seller-account report or Actor run was performed.*

## Start with a bounded public sample

The [Amazon Product Search Actor output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) documents fields including `keyword`, `rank`, `page`, `asin`, `isSponsored`, `price`, `reviewCount` (ratings count), `boughtPastMonth` (the displayed rounded or threshold purchase signal), and optional category-specific `bestSellersRank`. Actual fields may be absent. The schema does not document customer click counts, query-level conversions or exact sales.

Keep marketplace, keyword, timestamp, search filter, requested cap and returned coverage with the dataset. Do not assume the first returned rows are the complete first page or the first five organic results. If sponsored entries were excluded, that is a different sample from one that includes them. Where the sponsor flag is unknown, leave it unknown.

## Count positions and product identities separately

Here is a fictional export of ten visible positions with nine distinct product identities. Letters are invented examples, not valid ASINs. A appears twice, once with a sponsored flag and once without it.

| Visible position | Product | Sponsored flag |
|---:|---|---|
| 1 | A | Yes |
| 2 | B | No |
| 3 | A | No |
| 4 | C | Yes |
| 5 | D | No |
| 6 | E | No |
| 7 | F | Unknown |
| 8 | G | No |
| 9 | H | No |
| 10 | I | No |

The first five positions account for 5 of the 10 observed positions, or 50%, by construction. Those positions contain four distinct products (A, B, C and D), which is 4 of 9 distinct identities across this sample. Neither ratio is a share of shopper clicks.

Keep all observations, then make a separate product view grouped by marketplace and ASIN. Do not discard repeated positions before preserving their context. This table has two sponsored positions, seven marked non-sponsored and one unknown; it does not tell us how many impressions or clicks any of those positions received.

## Same search ranking, different click data

For a purely fictional comparison, suppose an independently authorized report happened to use the **same query and product group**, with a total of 100 measured clicks per scenario:

| Hypothetical report | Clicks to A–D | Other clicks | Share for A–D |
|---|---:|---:|---:|
| X | 80 | 20 | 80% |
| Y | 45 | 55 | 45% |

Both could coexist with the exact same public position table. Nothing in the visible positions determines which click distribution occurred. This is an example about a chosen group of four products, **not** the top-five-products metric of any official report.

Six offline assertions checked the ten positions, nine identities, four identities in the first five, sponsorship counts, and the two hypothetical ratios. These are arithmetic checks on invented data, not an Amazon result or a sales estimate.

## Ask the right question before ordering samples

Amazon's own [Product Opportunity Explorer](https://sell.amazon.com/tools/product-opportunity-explorer) uses customer behavior in Seller Central to describe demand, buying patterns, competition and conversion. A public search snapshot can help you find the products to investigate, but it is not a replacement for that authorized evidence.

In [a public seller discussion](https://www.reddit.com/r/AmazonFBA/comments/1yhrwr1/before_you_pick_a_product_check_this_free_amazon/), a commenter asked whether high click concentration in an off-season niche might reflect which sellers still had inventory. That is a sensible question to test, not proof of the cause. Keep the actual report's defined niche or query, date range, and click denominator separate from your public snapshots. Compare the same season across periods when data is available; do not substitute ratings, category rank, purchase badges or product count for actual click share. A small observed assortment may reflect selected filters, collection limits or other conditions rather than market saturation.

If you only have the public data, label click share and demand conversion unknown. Use the shortlist to inspect dimensions, price context, availability and review themes where supported. A product's ratings count or purchase signal is not an exact number of sales or a measure of your expected return.

Optional paid collection: [TubeText Amazon Product Search](https://apify.com/tubetext/amazon-product-search-scraper). Check [current pricing](https://apify.com/tubetext/amazon-product-search-scraper/pricing) including startup and optional detail charges before running. The guide does not guarantee market access, profit, ranking stability, exact stock, or access to private seller reports.
