# Compare Amazon Subscribe & Save with the one-time price

If you're comparing the cost of buying one pack today, start with the one-time offer. If you're comparing recurring orders, use the actual subscription terms. Treat an initial subscription price and a later delivery as separate observations.

Amazon's [pricing help](https://digprjsurvey.amazon.com/csad/help/node/GQ6B6RH72AX8D2TD) describes the one-time price as the current Featured Offer for a one-time purchase. The Subscribe & Save discount can be based on the one-time price for the same item and seller, but the subscription price can change on future orders. Amazon's [seller overview](https://sell.amazon.com/programs/subscribe-and-save/) describes Subscribe & Save as recurring and explains that order grouping can affect the discount.

## Record the offer mode, not just the number

For each observed offer, record the marketplace, exact ASIN and pack size, seller if shown, destination, timestamp, price and currency, and whether it is one-time, first subscription delivery, or later delivery. Keep coupon and eligibility evidence separately. If the mode isn't visible in your data, mark it unknown rather than assuming the cheapest number is the one-time offer.

| Fictional observation, same 12-pack | Pack price | Per unit |
| --- | ---: | ---: |
| Buy once today | $24.00 | $2.00 |
| First subscription delivery, if eligible | $18.00 | $1.50 |
| Later subscription delivery after the underlying price changes | $25.20 | $2.10 |

In this example, the first delivery saves $6 before tax and shipping, while the later delivery is $1.20 above today's one-time benchmark. That comparison is not a prediction of what a one-time purchase would cost on the future delivery date. Compare future alternatives using a fresh observation when possible.

If you already have [TubeText Amazon product snapshots](https://apify.com/tubetext/amazon-product-search-scraper/output-schema), use search results to shortlist exact products. Check the underlying product detail and selected purchase mode for ambiguous rows; the Actor's published schema doesn't promise both subscription and one-time prices or compute a future charge. Keep your chosen offer evidence alongside the snapshot.

Numbers are synthetic; no order, checkout, or Actor run was made.