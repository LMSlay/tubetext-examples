# Do not divide Amazon complaint mentions by the product's rating count

If you are comparing complaints about a product, the number next to its stars and the number of review texts you read are different denominators. Amazon distinguishes the total rating count from individual written reviews, and [Amazon explains](https://buywithprime.amazon.com/knowledge-center/reviews-from-amazon) that its overall star rating is not a simple average. Some shoppers leave a star rating without writing review text; [Amazon's seller support](https://sellercentral.amazon.com/seller-forums/discussions/t/f248779e-5a8d-4606-81f1-53042e95b85e?mons_sel_locale=en_US) describes that distinction.

| Fictional observation for one listing | Value |
| --- | ---: |
| Displayed rating count | 1,240 |
| Displayed star rating | 4.2 |
| Distinct readable excerpts in a selected sample | 20 |
| Excerpts mentioning a loose lid | 4 |

Report **4 of 20 sampled excerpts mention a loose lid**. Neither 4/1,240 nor 4/20 is an estimate of the share of all buyers affected. You cannot reconstruct a 4.2 rating by averaging the exported excerpts. A higher aggregate rating count in the next snapshot does not establish that more written comments are accessible.

1. For the aggregate, record the marketplace, exact product and selected variant, source link and capture time. [Check for a shared ratings pool](amazon-compare-same-variant-asin.md) before comparing or combining variants.
2. For complaint text, record how the sample was selected, the cap, the number of distinct readable reviews, and whether excerpts are truncated. Keep a missing sample separate from a confirmed zero mentions in readable text.
3. A Verified Purchase badge provides purchase context when present. Do not automatically label an unbadged review fake or use badge share to infer the store's review weights.

The [Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper) documents a product-level review count and optional excerpts when exposed. This fixture uses no live seller data or Actor run.