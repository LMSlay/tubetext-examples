# Why the cheapest gas station can change when you pay by card

If a ZIP-code export lists a station at $3.09/gal, that number may be the cash price. The [Gas Prices Scraper output schema](https://apify.com/tubetext/gas-prices-scraper/output-schema) defines `price` as the selected grade’s credit price, or its cash price if credit is unavailable. `priceUpdatedAt` is the report time for that selected value. A list sorted by `price` can therefore mix payment methods.

## Build a card-only shortlist from a saved export

1. Filter to successful station rows, one location, one grade and one unit. This example uses US regular in dollars per US gallon. Keep the station ID and the original fields.
2. Rank regular credit from `regularCredit`. Mark a missing credit quote as unknown, not as zero or as the cash fallback. If you chose regular and a credit quote is present and matches the documented selected value, its `priceUpdatedAt` can be used for that selection. Otherwise require a timestamp explicitly tied to the quote, or mark freshness unknown.
3. Set a freshness cutoff for your own use case. Keep unknown and stale quotes visible as excluded rows, so an empty shortlist means “no qualifying quotes,” not “no stations.”

| Fictional station | Selected `price` | Regular credit | Selected quote age | Card shortlist, max age 4h |
| --- | ---: | ---: | ---: | --- |
| A | $3.09 | Missing | 20 min | Unknown card price |
| B | $3.29 | $3.29 | 50 min | $3.29 |
| C | $3.19 | $3.19 | 12 h | Stale |

A is first by the mixed field. C has the lowest observed credit quote, but it fails the chosen cutoff, so B is the only qualifying card quote. At 12 gallons, B’s reported $3.29 is $39.48; the $37.08 implied by A’s cash observation is not a confirmed card total.

These are invented observations, not live pump quotes. The [Actor documentation](https://apify.com/tubetext/gas-prices-scraper) describes the grade-specific fields and optional price-age filter. This example applies a card-only filter to saved rows; no Actor was run and no pump price was verified.
