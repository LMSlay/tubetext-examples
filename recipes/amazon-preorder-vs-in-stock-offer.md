# Keep Amazon pre-order prices out of an in-stock price ranking

A product can have a price and still not be in stock. Decide whether you need an item currently in stock or are willing to wait for a pre-order before sorting prices.

[Amazon's Creators API OffersV2 reference](https://affiliate-program.amazon.com/creatorsapi/docs/en-us/api-reference/resources/offersV2) gives availability and price separate fields. It distinguishes pre-order, currently in stock, limited stock, lead time, and other states. These are offer observations, not delivery guarantees. The API reference also says that OffersV2 covers featured offers, so its status doesn't establish inventory across all sellers.

## A small worked example

These are invented product observations from the same marketplace, with prices in USD. For this example, the buyer wants an in-stock offer.

| Offer | Observed price | Availability evidence | Include in in-stock ranking? |
| --- | ---: | --- | --- |
| A | $24 | Pre-order | No |
| B | $29 | In stock | Yes |
| C | $26 | Not recorded | Unknown |
| D | $27 | Available after a lead time | No |

The cheapest confirmed in-stock match in this example is **B at $29**. If you're tracking all advertised prices, you can report A's $24 separately as a pre-order, not as the current in-stock minimum. Don't replace C's missing evidence with in stock or sold out.

1. Match the exact child ASIN, condition and seller or offer when comparing snapshots. Keep the availability wording and observation time with the price; don't classify by the presence of a price or button alone.
2. [TubeText Amazon Product Search](https://apify.com/tubetext/amazon-product-search-scraper) documents availability with optional product details. Its public product page does not promise Amazon Creators API enum values. Treat a missing or ambiguous export as unknown, and verify the exact offer before acting on it.
3. If you need delivery by a particular date, confirm the seller's delivery estimate for your destination separately. In stock does not establish arrival or final checkout price.

The ranking was checked with fictional data. No Amazon product, checkout, or Actor run was tested. TubeText Labs maintains the Actor.
