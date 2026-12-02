# Compare Amazon Renewed offers without losing condition

Use the marketplace and ASIN to identify a product page, then keep the actual offer's condition and seller. [Amazon's US Renewed seller help](https://sellercentral.amazon.com/help/hub/reference/external/GZZVY5QX4DZHWHSW) describes a narrow but useful case: approved sellers in Wireless and PC can list Good and Acceptable conditions under the same Renewed ASIN. The ASIN alone therefore does not select a condition.

| Illustrative offer | What the comparison should retain |
| --- | --- |
| Same Renewed ASIN, seller A, Good, $360 delivered | A Good-condition quote at the observed time. |
| Same Renewed ASIN, seller B, Acceptable, $325 delivered | A different condition. This is not a $35 price drop for the Good offer. |

1. Confirm the marketplace, exact model, capacity and bundle. Then record condition as shown, seller, delivered total and observation time. Keep the page and offer link or ID when available.
2. Compare a time series within the same condition and terms. If a panel shows the cheapest offer regardless of condition, label it that way. Store new-product prices separately rather than merging them with Renewed offers.
3. Check the current seller's offer and [Amazon Renewed condition guidance](https://digprjsurvey.amazon.com/csad/help/node/GRAS7M4E8YJCLWH7) before using the comparison to buy. Missing condition means unverified, not new. Do not generalize the US Wireless/PC rule to another marketplace or category.

The [TubeText Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper) documents ASIN, observed prices and seller in its detail example. Use that to shortlist pages, then verify condition on the offer itself; the public schema does not establish a complete condition-by-seller feed. [Check event pricing](https://apify.com/tubetext/amazon-product-search-scraper/pricing) before running. TubeText Labs maintains the Actor. The offers above are synthetic; no request, purchase or Actor run was made.
