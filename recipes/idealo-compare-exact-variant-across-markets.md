# Compare the same idealo product variant across markets

Start with product identity, then compare prices. A shared model nickname does not guarantee the same capacity, bundle, or market version. Equally, a correctly matched product is not necessarily available for the same delivery destination.

## Build a shortlist that preserves the exact item

1. Choose the exact model, capacity, and bundle. Save the idealo product URL or ID. When the source or merchant provides a manufacturer barcode (GTIN/EAN) or manufacturer part number, keep it with the original title. [idealo's merchant documentation](https://partner.idealo.com/uk/learning-center) recommends these identifiers for its own matching. [GS1](https://support.gs1.org/support/solutions/articles/43000734083-how-many-gs1-gtins-do-i-need-when-i-have-a-product-with-many-sizes-and-colours-) explains why distinct sizes and colours generally need distinct identification.
2. Feed the confirmed idealo ID into `products` and explicitly pick `markets`. The [TubeText schema](https://apify.com/tubetext/idealo-price-scraper/input-schema) documents shared idealo product IDs across markets; keyword discovery starts on idealo.de. It is not a separate local keyword search in each country. Treat an unfamiliar return as a candidate until you verify its item attributes. The input schema does not promise a dedicated GTIN search option.
3. Check the actual merchant row for product contents, condition, seller, and currency. Compare like for like. Keep offers with unknown identity separate from confirmed matches, and keep no-offer markets separate from missing data. For the remaining prices, [compare known totals including shipping](idealo-compare-price-including-shipping.md) rather than silently converting local totals into cross-border checkout prices.

| Fictional listing | Visible item identity | Local total | Use in a 256 GB new, device-only comparison |
| --- | --- | --- | --- |
| Germany, Phone Q | 256 GB, new, device only | €510 | Include |
| France, Phone Q | 128 GB, new, device only | €475 | Exclude: different capacity |
| France, Phone Q | 256 GB, new, smartwatch bundle | €539 | Exclude: different contents |
| United Kingdom, Phone Q | 256 GB, new, device only | £460 | Variant match; compare currency and eligibility separately |

A single converted price still does not establish duties, payment fees, warranties, or whether a merchant will ship to you. This is a fictional reconciliation example, not a live scraping run, quote, or checkout.
