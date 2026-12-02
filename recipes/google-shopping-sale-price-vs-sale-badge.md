# Google Shopping sale price vs. sale badge

A lower public price can be real even when Google Shopping shows no sale badge. Track the **observed offer price** and the **visible badge** separately. A badge also does not prove that today’s checkout will match what you saw.

## An exact-threshold example

A fictional U.S. merchant lowers an item from $100 to $95 and shows both prices on the product page. That is exactly 5% off. [Google’s U.S. free-listing annotation requirements](https://support.google.com/merchants/answer/9017019?hl=en) say the reduction must be **greater than** 5% and **less than** 90%. The example misses that condition even though the lower price can be real. At $94, it would meet the percentage condition, which alone does not guarantee an annotation.

Rules differ by country and placement. For example, Google lists a base-price history condition for free listings in Germany, so don’t copy the U.S. checklist into a German feed review.

## Keep useful evidence

- For a public offer, record market, variant, currency, source URL, capture time, observed price and the annotation if visible. Leave an unrecorded badge unknown; a price-only export cannot establish that it was absent.
- If you own the feed, compare its base and sale prices with the public landing page. Check country and placement in Google’s requirements. For snapshots taken on either side of a promotion, [check the sale window separately](google-merchant-sale-window-timezone.md).
- For cross-merchant price comparison, a public snapshot such as those documented by [TubeText’s idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper) can be a starting point in its supported markets. It does not expose private Merchant Center fields, confirm Google badge eligibility or validate checkout.

This example is synthetic. No feed changes, checkout or Actor run were made.
