# Amazon US: Typical Price is not the median of the price-history graph

A low point on the graph tells you what Amazon showed for a day, not necessarily what shoppers paid. Amazon's [US seller announcement](https://sellercentral.amazon.com/seller-forums/discussions/t/f48a1fe5-aa8e-4806-b687-2d9aeec5c351?mons_sel_locale=en_US) distinguishes the graph's daily lowest Featured Offer from Typical Price, a reference price based on eligible purchases. **List Price** is another reference price and has its own validation rules. Save the actual label; don't call every crossed-out price Typical Price.

| Fictional evidence for one child ASIN | What you can conclude |
| --- | --- |
| Graph shows $75 below the prevailing $100 non-promotional median on 46 of 90 days, assuming the merchant can establish that median | Under the US rule effective May 18, 2026, Amazon may include eligible promotional sales when more than half the days fall below that median. The displayed days still do not determine the paid-sales median. |
| Today's page shows $74 and a crossed-out $100 | Those are two displayed values in this observation. If the reference label is unavailable, leave its type unknown. |
| A coupon badge is also visible | Record it separately. Do not treat the badge as proof that a shopper redeemed it. |

Read the [Seller Central FAQ](https://sellercentral.amazon.com/help/hub/reference/external/GFQCDTDE2HV9NMVV) before interpreting promotions or excluded sales. The method and exclusions are Amazon's, not rules to infer from a price trace or apply automatically to other marketplaces.

For a comparison sheet, retain the observed date, marketplace, child ASIN, seller where available, currency, observed price, and exact reference label. If the visible seller or variant changed, note the change before interpreting the trend. See [how to compare the Featured Offer and delivered price](amazon-featured-offer-vs-lowest-price.md) and [how to record coupons separately](amazon-coupon-vs-listed-price.md).

[TubeText Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper) records public product and price observations; it doesn't supply eligible private paid-sale transactions or authenticate a retailer's savings claim. Check [current usage pricing](https://apify.com/tubetext/amazon-product-search-scraper/pricing) before a run. TubeText Labs maintains the linked Actor. The numbers are fictional; no live price, order or Actor run was tested.
