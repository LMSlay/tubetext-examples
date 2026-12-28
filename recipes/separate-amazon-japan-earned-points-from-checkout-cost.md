# Separate Amazon Japan earned points from today's checkout cost

When comparing Amazon.co.jp offers, a points award is not the same as an immediate discount. Keep the displayed JPY price, coupon, points offered, points redeemed from an existing balance, and points ultimately awarded in separate columns.

[Amazon Japan's points help](https://digprjsurvey.amazon.co.jp/csad/help/node/GGB6FCM85P9UKC7T) explains that an available point can be used for one yen of eligible purchases, but pending points cannot be spent. The award can be capped by the payment amount after a coupon, and the displayed percentage is rounded. The [points terms](https://digprjsurvey.amazon.co.jp/csad/help/node/G201998170) also distinguish pending, available, expired and reversed points. Consequently, do not subtract newly advertised points from the amount payable today.

## Comparison workflow

1. Collect like-for-like JP offers: exact ASIN/variant, seller if verified, currency, observation time and listing price. Keep the original coupon label separately.
2. If the source shows an award, retain its exact count and duration/eligibility evidence. Unknown points stay unknown; a rounded percentage alone does not establish the count.
3. For the buyer's authorized checkout, identify the actual item discount, shipping, tax and existing points applied. Report the remaining cash payment separately from points already spent; existing points are an asset used as payment, not another newly earned reward.
4. For a future-value scenario, subtract only the value of newly earned points expected to become available and be used before expiry. Label it conditional; reconcile against the buyer's actual points ledger after fulfillment. A cancellation, return or expiry can change the result.

### Fictional JPY examples (one eligible item per row; taxes/shipping assumed included)

| Offer | Item price before coupon | Verified coupon | Previously owned points used | Cash now | Newly earned points after fulfillment | Conditional cost if all newly earned points are used later |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A | ¥9,000 | ¥0 | 0 | ¥9,000 | 900 | ¥8,100 |
| B | ¥8,500 | ¥0 | 0 | ¥8,500 | unknown | unknown |
| C | ¥600 | ¥550 | 0 | ¥50 | 50 (award advertised as 90, capped by eligible post-discount amount) | ¥0 |
| D | ¥9,000 | ¥500 | 300 | ¥8,200 | 400 | ¥8,100 |

B is cheaper upfront than A, but the adjusted comparison is unresolved unless B's earned points are verified. For D, the checkout consumes ¥8,200 cash and 300 prior points; the economic scenario is ¥8,500 minus the ¥400 new points, not ¥8,200 minus ¥400. C is not a free purchase: ¥50 is still paid today and the future value assumes points actually become available and are redeemed.

For a public data pipeline, [TubeText's Amazon input schema](https://apify.com/tubetext/amazon-product-search-scraper/input-schema) includes JP, and its [output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) documents `price`, `priceText`, `listPrice`, `coupon`, `currency` and `marketplace`. These describe observed listing evidence; they do **not** document a dedicated earned-points field, buyer eligibility, a private points ledger or the final checkout. Leave any manually reconciled points field blank until separately verified. See also [Amazon coupon evidence](amazon-coupon-vs-listed-price.md). The examples are static arithmetic, not live orders, Actor runs, or a claim of savings.
