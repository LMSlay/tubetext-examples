# Amazon Featured Offer vs the lowest delivered price

A displayed Amazon price is a snapshot, not a national price floor. On a product page, the Featured Offer (often called the Buy Box) is the offer attached to the main purchase button. [Amazon explains](https://sellercentral.amazon.com/help/hub/reference/external/G201687530?langue=en_US) that it selects from eligible offers using factors such as price, availability and the customer's shipping address. [Its seller guidance](https://sellercentral.amazon.com/help/hub/reference/external/G201687550?locale=en-DE) also distinguishes offer prices including shipping, delivery speed, Prime eligibility and variations.

## Match the buying context first

- Record the same marketplace, exact child ASIN, condition, quantity, delivery area, Prime status and observation time. Use an agreed delivery area, not a buyer's full address, in shared reports.
- Keep item price, shipping and delivery promise separate. Compare item plus known shipping before tax; if shipping is unknown or an offer cannot ship there, do not rank it as the cheapest delivered price.
- Keep the Featured Offer flag separate from the minimum of the observed eligible offers. If there is no Featured Offer, check other buying options rather than calling the product unavailable. Neither snapshot is a checkout quote.

| Fictional offer at one destination | Item | Shipping | Before-tax total |
| --- | ---: | ---: | ---: |
| Seller A, Featured Offer, arrives Friday | $24 | $0 | $24 |
| Seller B, other offer, arrives Tuesday | $20 | $6 | $26 |
| Seller C, other offer, arrives next week | $22 | $0 | $22 |

Sorting by item price picks B. Sorting by observed delivered subtotal picks C. A remains the observed Featured Offer. The table does not establish which factor made A win, and another destination can change the valid offers.

[TubeText Amazon Product Search](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) is useful for shortlisting ASINs from prices, visible delivery messages and optional product details. Its [public input schema](https://apify.com/tubetext/amazon-product-search-scraper/input-schema) does not document a delivery-postcode input. Do not infer a postcode-specific landed price, a full seller roster or a guarantee of Featured Offer coverage from a search row. Check the [current event prices](https://apify.com/tubetext/amazon-product-search-scraper/pricing) before running. No live product or cart was checked for this example.
