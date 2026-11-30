# Shortlist TikTok Shop products before collecting SKU stock

When you already have US TikTok Shop store or category links, use [TubeText TikTok Shop Product Scraper](https://apify.com/tubetext/tiktok-shop-product-scraper) to build a shortlist, then fetch SKU details only for products you want to track.

1. **Discovery:** turn off `includeDetails` and use store or category links. Listing cards are for title, price, published sold count and rating. A store only contributes its first 20 products; a category is also a sample. A product missing from the export is not necessarily removed or out of stock.
2. **Tracking:** use known product URLs for the shortlist and enable details. Save the observation time and join on `productId` and `skus[].skuId`. Use JSON to preserve individual variant IDs, available flags, prices and stock instead of relying on the overview columns. Keep missing variants distinct from a SKU with an observed stock of zero.
3. **Interpret changes carefully:** the listing's `soldCount` is a cumulative product-level field, not sales by SKU. A stock decline could reflect more than purchases, and a stock increase could reflect replenishment. Don't label stock changes as units sold by variant.

### Budget example

If discovery delivers 200 billed listing cards and the shortlist delivers 20 billed detail rows, the [Free-plan price table](https://apify.com/tubetext/tiktok-shop-product-scraper/pricing) implies $0.30 + $0.08 before credits and start events. With one applicable $0.00005 start for each of two runs, that's $0.38010. Fetching 200 billed detail rows in one run with one applicable start would be $0.80005, but gives you a different dataset: details for every returned product.

The counts are fictional. This compares listed charges, not an actual bill or a promise of storefront coverage.
