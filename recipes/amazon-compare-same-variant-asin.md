# Compare Amazon ratings without mixing product variants

Two Amazon listings can show the same rating count because some variations share ratings. Adding those counts can double-count the same feedback. A switch to another flavor or model can also change the displayed count without anyone posting a new review.

[Amazon's US review-sharing guidelines](https://sellercentral.amazon.com/help/hub/reference/external/G74DLBUEHT5GY88C) allow sharing for eligible minor differences, such as certain color or pack-size choices, but not for variants with significant differences. Actual sharing depends on the product and the variation theme.

## Keep a stable record

1. Capture the marketplace, selected ASIN, exact options, source URL, timestamp, rating and displayed count. Compare the same marketplace and selected ASIN over time.
2. Leave sharing status unknown unless you have evidence. Matching counts alone do not prove a shared pool. If two variants are confirmed to share ratings, show the count once at the sharing-group level rather than counting it for each item.
3. Keep the page's aggregate count separate from individual review excerpts. [TubeText's Amazon product scraper](https://apify.com/tubetext/amazon-product-search-scraper) describes `reviewCount` and optional `topReviews` when a detail page exposes them. The excerpts are a sample, not a complete review export. A missing sample does not mean there are no reviews. Check a review's variation label before attributing it to a specific model or pack.

**Fictional example:** blue and black versions each show 420 ratings and are confirmed to share them. The observed pool is 420, not 840. A related model that shows 92 is a separate observation; do not assume the 92 reviews are new or distinct without verifying what the count covers.

Check the Actor's [current Pricing tab](https://apify.com/tubetext/amazon-product-search-scraper/pricing) before requesting detail pages. This is a fictional illustration, not a live result or a claim about any seller.
