# Separate an Amazon coupon's discount budget from fees and late redemptions

A $1,000 coupon budget is not a promise that the full promotion costs at most $1,000. When comparing public Amazon offers for sourcing, keep buyer-facing discounted prices separate from the seller's own promotion expenditure and realized margin.

## US coupon example (rules checked December 31, 2026)

Amazon's indexed [coupon budget help](https://sellercentral.amazon.com/gp/help/external/G202189370?locale=enUS) describes a discovery cutoff around 80% of the entered budget and an approximately 30-minute redemption window after discovery is switched off. Redemptions can exceed the entered budget. Do not assume a fixed final number of redemptions from that cutoff.

The indexed [US coupon fee schedule](https://sellercentral.amazon.com/gp/help/external/GM2HYLSWFBZ267BB?mons_sel_locale=en_US) describes a $5 fixed amount for an applicable coupon plus 2.5% of redeemed-coupon sales after discount, with the variable component limited to $2,000. Those amounts are separate from the discount budget. Fees remain charged on returned items; other promotion fees can also apply. Verify the actual Seller Central campaign terms, especially tax, eligibility and billing timing. Direct public opening of these help pages required JavaScript/sign-in; the figures here reflect their indexed official text, not an authenticated account statement.

Synthetic example: same US SKU at $24 before a $4 coupon; every eligible redemption is one unit at $20, no tax or other promotion.

| Event | Units | Discount spend | Redeemed sales before returns |
|---|---:|---:|---:|
| Discovery cutoff in this example | 200 | $800 | $4,000 |
| Further eligible redemptions | 60 | $240 | $1,200 |
| Total | 260 | $1,040 | $5,200 |

The hypothetical $1,000 budget is exceeded by $40. The variable fee is $130, the applicable fixed fee $5. Total modeled promotion expenditure is $1,175 ($1,040 + $135), before tax and other costs. The 60 later redemptions are illustrative, not a forecast or guaranteed exposure. A $2,000 variable-fee ceiling is not a ceiling on discount expenditure.

For a separate unit-margin calculation, suppose landed cost, ordinary fulfillment/referral fees and other assigned costs combine to $15 per kept unit. Against the actual $20 paid, contribution before this promotion fee is $5 per kept unit. Allocating the $135 coupon fees across all 260 redemptions gives about $0.52 each, leaving about $4.48 per unit if all are kept. Do **not** subtract the $4 discount again from the $20. If items return, reconcile actual refunds, recovery value and other fees separately; the coupon fee does not automatically reverse. Never use the all-kept illustration as realized net profit.

## Use public observations without inventing seller data

[TubeText Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper) documents keyword, ASIN and link-based discovery with public price/list price and coupon information when available. Preserve ASIN, marketplace, observed offer, time and discount eligibility; a public coupon observation is not an authorized seller campaign ledger. Budget, clipped/redeemed units, effective buyer-paid amounts, actual charges, returns, tax and internal cost must come from the seller's authorized records. Missing values stay unknown, not zero.

Compare the buyer's actual eligible basket separately from the seller's economics. See [coupon vs listed price](amazon-coupon-vs-listed-price.md) and [promotion activity vs monthly fee billing](reconcile-2027-amazon-promotion-activity-with-monthly-fee-billing.md). This example is offline arithmetic only; no Actor, seller account, coupon creation or live purchase was run.
