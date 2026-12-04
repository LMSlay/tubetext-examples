# Check the return policy for the exact Google Shopping offer

A retailer's “30-day returns” banner isn't enough to compare two listings. Check the seller, country, item variant and any exception attached to that offer before deciding that both have the same return terms.

| Fictional US offer | What the comparison records | What it does not establish |
| --- | --- | --- |
| Seller A, $80, standard SKU | Merchant confirms 30 days and a $6 return shipping charge for this item | Refund of the original delivery charge |
| Seller A, $75, clearance SKU | Seller page says final sale for this exact SKU | That the store's general 30-day policy applies |
| Seller B, $78, exact standard SKU | Listing mentions returns, but the offer-specific window is unverified | That returns are free, or that the offer is final sale |

## Where the difference comes from

- Merchant Center lets sellers set defaults and assign exceptions to products with a [return policy label](https://support.google.com/merchants/answer/14011730). The [offer-level returns attribute](https://support.google.com/merchants/answer/17081382) is another way to specify a product's return terms instead of relying on the account default. A storefront banner alone won't tell you whether an exception applies.
- If you operate the feed, compare the exact item ID and target country against the configured policy. Google documents that an [unrecognized return policy label](https://support.google.com/merchants/answer/14994078) can fall back to the default. That is a feed diagnostic, not evidence that a seller will accept a return.
- If you're comparing public results, open the merchant's specific offer and follow its return link. Record the date, return window, condition requirements, any return shipping/restocking fee and the link that supports those fields. Keep unresolved values unknown and recheck at purchase. Do not copy a different product's rules or presume a commercial policy determines statutory rights.

If you start with an existing product export, use the price and offer link you actually captured, then verify returns separately. If a confirmed return window of at least 14 days is a requirement, keep Seller A's standard SKU eligible, exclude the confirmed final-sale listing from that comparison, and send Seller B to review. See also [comparing public and member prices](google-shopping-member-vs-public-price.md). The three offers are fictional. No purchase, return, or Actor run was made.
