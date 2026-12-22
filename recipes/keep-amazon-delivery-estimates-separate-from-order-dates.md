# Amazon delivery dates: keep product discovery, checkout estimates and actual delivery separate

A procurement shortlist can answer “which listings are worth checking?” without answering “will this item arrive before Friday?” A marketplace country is not a shipping destination, and a product listing is not an order.

## What each source can establish

- [TubeText Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper/input-schema): use keywords or ASINs to collect candidate products in a selected marketplace; optional product detail collection includes availability, seller and shipper. Its documented input has no delivery-postcode field. Do not treat an availability value or marketplace country as a postcode-specific delivery estimate.
- An explicitly destination-aware source (for example the [Real-Time E-commerce Data API](https://apify.com/openweb-ninja/real-time-e-commerce-data)) documents a delivery-postcode parameter. A returned estimate still reflects its observation context, not a guaranteed delivery commitment. Confirm the exact offer, shipping method and checkout terms when a deadline matters.
- [Amazon's Selling Partner Developer Services response](https://github.com/amzn/selling-partner-api-models/discussions/4568) distinguishes estimated delivery dates on merchant-fulfilled orders and estimates in fulfilled-shipment reports from actual delivery. Those are authorized order records, not a public pre-purchase shipping promise.

## Illustrative shortlisting workflow

1. Collect product candidates. Retain marketplace, child ASIN, observation time, seller and shipper if available.
2. For each serious candidate, obtain a destination-specific estimate from an appropriate source. Keep the destination, offer, observation time, earliest/latest delivery dates, and estimate type together. Use a shop/warehouse postcode where appropriate rather than publishing customer addresses.
3. Do not merge records solely by ASIN if destination, offer or shipping method differs. Do not fill a missing date with the fastest date found for another destination.
4. If the latest estimate is on or before the deadline, call it **estimated feasible**, not guaranteed. If no matching estimate exists, call it **unknown**. If it crosses the deadline, route the candidate for manual review.
5. After purchase, keep the actual order promise and carrier delivery events separately. A refreshed public listing must not overwrite historical order evidence.

Example only; these are invented observations, not scraped or tested offers:

| Product | Context | Latest estimated arrival | Need by Dec 25 | Decision |
|---|---|---|---|---|
| A | US, destination X, seller S1 | Dec 24 | Dec 25 | Estimated feasible |
| A | US, destination Y, seller S1 | Dec 28 | Dec 25 | Estimate misses deadline |
| B | US, destination unspecified, availability says in stock | Unknown | Dec 25 | Unknown |
| A | Authorized order, destination X; later actual delivery Dec 27 | Dec 24 at order time | Dec 25 | Estimate was earlier than actual |

A price monitor can keep the first-stage shortlist even when delivery evidence is missing. It should not turn that subset into a deadline-qualified inventory feed. This is a data-contract example, not a live Actor run or a claim of postcode-specific functionality. Actor start and collection events are charged according to the current [pricing page](https://apify.com/tubetext/amazon-product-search-scraper/pricing).
