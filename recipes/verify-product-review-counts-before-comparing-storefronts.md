# Verify what a product review count actually measures

An [audit shared by a Shopify Community member](https://community.shopify.com/t/i-audited-20-more-shopify-product-pages-this-week-half-had-duplicate-product-json-ld-19-of-20-were-missing-shipping-and-return-fields/733098) reported that some sampled pages showed reviews despite lacking an aggregate rating in the initial HTML, and that some had multiple product markup blocks. It is a small audit, not a prevalence estimate or a search ranking test.

| What you can verify | Report it as |
| --- | --- |
| No aggregate in the initial HTML; the matching product's count appears after rendering | Rendered only; record the URL, region and observation time |
| Two counts refer to the same product or variant and disagree | Conflict; preserve both and verify the producing theme/app before changing anything |
| One count belongs to a product group and the other to the selected variant | Different scopes, not necessarily a conflict |
| No count found in the page, rendered view, or allowed source | Unknown, not zero |
| The authoritative source explicitly says there are zero published reviews for this item | Verified zero for that source and scope |
| The export returns 20 reviews under a page limit | Sample size 20, not a total review count |

Check like-for-like identity first: canonical URL, product or variant identifier, storefront, and count type. Ratings can include submissions without written review text. Keep native product-level and variant-level evidence distinct. Multiple blocks alone are not a defect; test whether nodes for the same entity disagree.

For a merchant's own pages, [Google recommends Product markup in the initial HTML](https://developers.google.com/search/docs/appearance/structured-data/product-snippet) and [says not to aggregate reviews from other websites](https://developers.google.com/search/docs/appearance/structured-data/review-snippet). A marketplace export can help investigate review samples; do not use it to manufacture or patch your storefront's structured rating. This is an offline acceptance matrix. No page audits, rich-result claims or Actor runs were performed for these examples.
