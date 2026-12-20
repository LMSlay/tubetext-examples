# Tell an idealo price cut from offer turnover

A lower market minimum answers “what was the cheapest observed offer?” It doesn't tell you whether a seller lowered the price. A seller can enter or leave the visible results, the offer limit can change, or yesterday's and today's rows can be different variants.

Use the [TubeText idealo export](https://apify.com/tubetext/idealo-price-scraper) as the source of observations, then classify changes in your own spreadsheet or downstream workflow. The documented summary includes `productId`, `market`, `currency`, `offersReturned`, and `minTotalWithShipping`. The offer view documents `shopName`, `offerTitle`, `price`, shipping-inclusive total, and an offer link. This is a static example, not a live Actor run or a built-in alert.

## Decide what changed

1. Export offers, not only summaries. Keep the exact input product, market, currency, capture time, configured offer cap, and delivery or variant constraints alongside each export. Don't compare GBP with EUR.
2. Within the same product and market, match the same offer only when its link, variant, and seller are sufficiently stable. An observed marketplace name alone is not a seller identity. If the offer might be different, keep the market-level observation but leave attribution unresolved.
3. Compare shipping-inclusive totals only when known and under equivalent delivery conditions. Never use zero for a missing shipping amount. Record entry, exit, and missing or failed observations separately; don't substitute the latter for a confirmed price or write them over the last good baseline.

## Static acceptance examples

| Yesterday | Today | Classification |
| --- | --- | --- |
| Same offer A €114 total | Verified same offer A €108 total | Matched offer lower by €6 |
| A €114; B €122 | A €114; C enters at €106 | Observed minimum down €8; no matched cut shown |
| A €114; B €122 | Only B €122 visible; cap was lowered | Observed minimum up €8; A not observed, not confirmed removed |
| A €114 total | A €100 item price, unknown shipping | Total not comparable |
| A €114 total | Request failed | Missing observation; no price alert |

An offer-position change is not a seller identifier. Treat a market minimum alert and a same-offer price alert as two distinct outputs, especially for a capped sample.
