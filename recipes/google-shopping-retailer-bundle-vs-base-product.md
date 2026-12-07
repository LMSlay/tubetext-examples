# Compare a retailer bundle separately from the base product

Two offers can share a camera's product identifier and still sell different things. Before comparing prices, check the contents the buyer receives.

[Google Merchant Center's bundle rule](https://support.google.com/merchants/answer/6324449) describes a retailer-created package containing a main product plus different items. Its [GTIN guidance](https://support.google.com/merchants/answer/6324461) says to use the main product's identifiers for a retailer-created bundle, but the bundle's own assigned identifiers for a manufacturer-created package. Thus a matching GTIN is not proof of identical contents. A retailer multipack of identical units is a [different case](google-merchant-multipack-vs-unit-price.md).

## Synthetic offers, one destination

All figures are illustrative delivered prices before tax. The identifiers below are labels, not real GTINs.

| Offer | Feed identifier | Contents | Delivered |
| --- | --- | --- | ---: |
| Bare camera | Camera ID | Camera | $399 |
| Retailer's own kit | Same camera ID | Camera and case | $429 |
| Manufacturer kit | Factory kit ID | Camera and branded case | $445 |

For a buyer who wants only the camera, the bare $399 offer is cheapest. If the buyer needs the case and an acceptable case costs $40 delivered on its own, bare plus case costs $439. The retailer kit costs $429; it is $10 less than buying separately **if** the case is acceptable. Dropping the retailer kit as a duplicate of the base camera loses that option. Treat the brand of the second case, warranty and returns as separate facts to verify, not assumed equivalents.

Keep the source offer ID or URL, observed contents, country, currency and delivered total. If the listing does not show the contents, mark them unknown rather than assuming the title, thumbnail, shared barcode or generic “kit” label tells you everything. For a feed you manage, verify the rules for that exact listing in Merchant Center; for a competitor, use the published offer rather than treating your observed snapshot as access to their feed.

[TubeText's idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper/output-schema) can provide public offer snapshots, including price and shipping when shown. Check kit contents and final delivered terms separately. This guide does not claim it exposes Google's bundle flags or verifies checkout. No live offer or Actor was run.
