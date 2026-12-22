# Keep Amazon used offers separate from a featured new price

A merchant watching second-hand books or electronics needs a comparable offer for the same item condition, not just a single product-level price. In [Amazon's public SP-API issue #5377](https://github.com/amzn/selling-partner-api-models/issues/5377), opened September 2026, a books seller reported a competitive-summary response showing the featured winner for new items but not the used winner. The issue is a user report about a specific interface, not evidence that every Amazon listing or data provider behaves this way.

A visible seller offer is different from the Featured Offer (often called the Buy Box). A product-level price or a minimum in an offers array does not identify the winner for another condition grade.

## Compare quotes in the right scope

Fictional example for one ASIN, one marketplace and one observation time; numbers and names are illustrative.

| Observed offer | Condition | Item price | Shipping | Featured status |
|---|---|---:|---:|---|
| A | New | $20 | $0 | Explicit featured winner |
| B | Used – Good | $9 | $4 | Not disclosed |
| C | Used – Very Good | $14 | $0 | Not disclosed |
| D | Used – Good | $11 | $0 | Not disclosed |

For the used-good offers, D has the lower observed landed amount before other taxes or fees ($11 versus $13). This still does not identify the used Featured Offer. For the new condition, A is the observed featured winner. The used winner is **unknown**, rather than $9, $11, $20 or zero.

Keep the ASIN, marketplace, delivery context, grade, seller, fulfillment, item price, shipping, currency, observation time and explicit featured status as separate fields where available. If the feed does not label a winner for the relevant condition, keep that fact as unknown. A capped or incomplete list of offers also cannot establish a minimum across all sellers.

Do not feed a missing condition-specific price into an automated repricer as a replacement from a different condition or as a zero. If the business decision depends on a used-grade winner, verify the actual comparable offer through an authorized source first.

## Choosing an export

[TubeText Amazon Product Search](https://apify.com/tubetext/amazon-product-search-scraper) documents product price and optional detail fields such as seller and availability. It is useful for building an initial product watchlist. Its public documentation does not establish a separate featured winner for each condition grade or a complete list of competing offers.

[Arcadium's listing](https://apify.com/arcadium/amazon-products) describes Buy Box and other-offer records; [CleanPull's listing](https://apify.com/cleanpull/amazon-product-scraper) describes individual seller offers. These are different documented contracts, not proof they return both new and used winners for every ASIN. Check the actual sample and coverage rather than assuming that an offer array provides that field.

No Actor or Amazon request was run for this guide; it is a static comparison example, not an offer quote, seller-account diagnostic or repricing recommendation. Published by TubeText Labs.
