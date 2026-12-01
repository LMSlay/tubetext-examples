# Check Amazon multipack unit prices without fetching every detail page

Use broad search to build a shortlist, then verify the exact offers you may act on. An attractive price on a search card doesn't establish the pack size or the one-time price for the selected variation.

1. Search with `includeDetails: false`. Keep the marketplace and child ASIN when available. Use the card's price and pack label only to shortlist, not to send a deal alert.
2. Look up the exact public product URL or ASIN for the shortlisted offers. Check the selected variation, number of units, amount in each unit, seller, availability, delivery context and one-time price. Keep subscription prices separate, and mark unknown pack sizes instead of guessing them.
3. Compute unit price from independently verified quantity. For example, a fictional $24 pack with 12 bottles of 16 fl oz costs $0.125/fl oz. It misses a $0.12 cutoff even if the card shows $0.10/fl oz. Dividing $24 by that displayed rate to infer 240 fl oz would repeat the mistake.

## Budget the shortlist

At the [published Apify Free rates](https://apify.com/tubetext/amazon-product-search-scraper/pricing), suppose a broad search delivers 93 products and an exact-ASIN follow-up delivers product and detail for eight shortlisted items. Before credits, the estimated events are:

| Approach | Events assumed | Estimated cost |
| --- | --- | ---: |
| Search, then verify eight | 101 products across both runs, 8 details, 2 applicable starts | $0.28210 |
| Open details for all 93 | 93 products, 93 details, 1 applicable start | $1.11605 |

The second lookup can charge for the product again as well as the delivered detail. Use the current price table, not a headline price that covers just one event. The [input schema](https://apify.com/tubetext/amazon-product-search-scraper/input-schema) documents search and exact lookup options; the [output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) doesn't promise a validated unit-price denominator or a subscription price. This is a worked estimate with assumed paid events, not an Actor run, a bill, or a guarantee the first pass finds every qualifying product.
