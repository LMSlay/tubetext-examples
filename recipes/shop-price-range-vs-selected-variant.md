# Tell a TikTok Shop price-range change from a price change on your selected SKU

The lowest price shown for a product can change even when the variant you track costs the same. Keep a separate record for the product's range and for the selected SKU.

| Fictional same-product snapshot | Small, SKU S | Large, SKU L | Observed minimum |
| --- | ---: | ---: | ---: |
| Monday | $11 | $18 | $11 |
| Tuesday | $9 | $18 | $9 |

A chart of product minimums would show a $2 drop. For the large size, the change is $0. Label the first signal “observed product minimum changed” and reserve “tracked price changed” for a comparison of the same SKU.

1. Capture marketplace, product ID, SKU ID, currency, and time for each observation. Compare the same variant and unit count; check for listing changes or reused labels when an ID differs.
2. Keep a missing or unavailable SKU separate from a price of zero. If the large variant is not present on Wednesday, leave its price unknown and verify the product detail page rather than filling it from another variant.
3. Keep visible item price separate from shipping, taxes and account-specific discounts. A public snapshot is not proof of the checkout price.

The [TubeText TikTok Shop output schema](https://apify.com/tubetext/tiktok-shop-product-scraper/output-schema) documents the lowest SKU price and variant information; use the [detail shortlist workflow](tiktok-shop-listing-cards-and-sku-snapshots.md) if you need a selected SKU rather than a product card. This example is fictional; no price, cart or Actor run was checked.
