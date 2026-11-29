# Estimate idealo price-check costs by product and country, not export rows

A price check is one product ID in one selected market. The summary and the individual shop offers from that check are not individually charged as price checks. Confirm your plan's current rate on the [pricing tab](https://apify.com/tubetext/idealo-price-scraper/pricing).

## Work through a three-country batch

Suppose you provide 10 distinct product IDs and select Germany, France and the UK. That is 30 planned product-market checks. If all 30 return offers, the posted Apify Free rate is 30 × $0.003 plus one $0.00005 Actor Start, or **US$0.09005 before credits**. If three combinations return `no_offers` and the other 27 return offers, the documented no-offers rule gives **US$0.08105** assuming the same start. A repeated run can add another start.

Keep the input and output scopes separate:

- In the [input schema](https://apify.com/tubetext/idealo-price-scraper/input-schema), `markets` defaults to Germany. Pick the markets explicitly. If using `searchQueries`, initial product discovery is on idealo.de; it is not an independent local keyword search on each selected market.
- `includeOfferRows: false` exports only the product-market summaries. It reduces exported rows, not the number of successful product-market checks in this example. `maxOffersPerMarket` limits offers read; a short list is not proof of full retailer coverage.
- Keep `no_offers`, errors and unobserved markets distinct. No offers in a snapshot is not a zero price. Check the run's charge breakdown instead of multiplying Excel rows by a unit rate.

This is a synthetic estimate, not a bill or live run. For comparing the returned offers, see [total price including delivery](idealo-compare-price-including-shipping.md); displayed prices do not replace the merchant's final checkout.
