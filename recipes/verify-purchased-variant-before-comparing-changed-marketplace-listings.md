# Verify the purchased variant before comparing changed marketplace listings

A current marketplace search card is useful for finding offers. It is not a receipt or a record of the specific configuration a buyer selected. When a listing changes after purchase, preserve these distinct records rather than treating the latest image as evidence of what was purchased.

## Evidence checklist

1. Retain the authorized order confirmation, exact chosen variant or option, seller, item identifier, quantity, purchase timestamp and any saved order-specific listing snapshot. Keep originals privately; redact names, addresses, order numbers and dispute identifiers from shared examples.
2. Preserve the product detail evidence from purchase time separately from later public observations. A screenshot of a hero image may depict a different option. Missing historical variant data is unknown, not proof that a feature was or was not promised.
3. Document the actual delivered item and its features, using authorized records. Record the date and source of that observation.
4. Record marketplace return eligibility, submitted return requests, carrier labels and shipping estimates independently. A shipping quote is not a payment; a promised refund is not a settled refund.

## Static example (invented, no marketplace calls)

| Record | Listing | Selected option | Sensor claim | Evidence time |
|---|---|---|---|---|
| A: saved order | lamp-123 | sensor | Yes | 2026-11-01 |
| B: page hero image | lamp-123 | unknown | Yes | 2026-11-01 |
| C: later search card | lamp-123 | unknown | Unknown | 2026-12-01 |
| D: delivered unit | lamp-123 | checked against A | No observed sensor | 2026-11-20 |
| E: another order | lamp-123 | plain | No | 2026-11-01 |

A and D can be compared for a possible feature mismatch only when the delivered unit is reliably tied to A. B alone cannot establish the selected option. C cannot establish what the buyer agreed to on November 1. E is not a match for A even though both have the same listing ID. A missing sensor field in C is unknown, not a negative claim.

For an invented return quote of EUR 100 and a refunded item price of EUR 40, keep the shipping quote separate from actual shipping debits and refund credits. If neither has posted, actual cash returned and actual shipping paid are **unconfirmed**, not EUR 40 and EUR 100.

## Where TubeText fits

[AliExpress Search Scraper](https://apify.com/tubetext/aliexpress-search-scraper) documents keyword-based search cards with observed prices, sold counts, ratings, shipping and badges. Use a permitted current search snapshot and record its collection time, country and currency as **candidate discovery only**. The public interface does not provide order-specific history, selected SKU entitlements, private disputes, proof of delivered features, or the actual cost or outcome of returns. Do not use a search-card badge to decide whether a specific order is eligible for free return.

The [AliExpress Free Return terms](https://terms.alicdn.com/legal-agreement/terms/platform_service/20221103012551766/20221103012551766.html) distinguish participating products, buyers and sellers, order-specific return procedures, and item-condition requirements; labels can change. Check the applicable current terms and the relevant authorized order details, rather than extrapolating from a later public card. This is an evidence organization guide, not a ruling about refund rights or a recommendation to collect restricted data.

Use only authorized records and permitted sources. Nothing in this example was scraped, ordered, charged, returned or refunded.
