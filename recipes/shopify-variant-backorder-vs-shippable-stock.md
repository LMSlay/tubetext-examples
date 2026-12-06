# Shopify: “available for sale” is not “ships now”

For a variant, an enabled purchase button and inventory on hand are different things. Shopify's [Storefront ProductVariant reference](https://shopify.dev/docs/api/storefront/latest/objects/productvariant) documents `currentlyNotInStock` for a purchaseable backorder, and warns that `availableForSale` alone can be true in a country where only pickup can fulfill the variant.

| Static observation for the exact variant | What to record |
| --- | --- |
| `availableForSale: true`, `currentlyNotInStock: true` | Backorder available; don't label as in-stock shipping |
| Available for sale, exact variant shows pickup only | Pickup offer for that market; not a delivered offer |
| Available for sale, inventory field unavailable, no delivery confirmation | In-stock shipping unknown, not zero and not verified |
| Storefront and checkout both show the selected variant can ship to the destination now | A verified observation for that market and time, not a future guarantee |

For sourcing, record the variant ID or exact size/color, country, currency, observed timestamp and delivery method. Keep an unverified row visible rather than dropping it as out of stock. Before ranking providers by “ships within 48 hours,” compare delivery or dispatch estimates on the same basis, not just an Add to Cart flag.

Use [TubeText product data examples](https://github.com/LMSlay/tubetext-examples) for public catalog snapshots, and verify delivery separately; a product export is not a live inventory feed. This fixture uses synthetic fields and has not run on a store or an Actor.
