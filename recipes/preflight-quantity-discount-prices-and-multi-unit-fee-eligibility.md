# Preflight quantity-discount prices and multi-unit fee eligibility

A multi-unit offer needs two independent checks: the selling price remains economically viable, and the actual order meets the fee program's conditions. A promotion can pass one and fail the other.

Amazon's [US announcement about expanded quantity discounts](https://sellercentral.amazon.com/seller-forums/discussions/t/36c41255-5d3c-4f21-a856-35e330909589) describes a January 15, 2027 transition. An eligible standard-size multi-unit order needs an effective price at least 5% below the regular single-item price. The discount amount varies with the product and order. This is a future program, not a promise that December orders qualify. The announcement also explains that shared percentage tiers use different consumer and business base prices, with separate rollout timing for automated pricing rules and exceptions for multipacks. Consult the applicable marketplace's fee schedule and current seller configuration before publishing a tier.

## Static preflight worksheet

These are invented examples in US dollars. The standard price of ASIN A is $20, the approved business price is $19, and the seller's illustrative all-in variable expense budget (before any fee credit) is $15 per unit. Assume the seller requires at least $2 of remaining contribution per unit. The figures are not Amazon fees, actual quotes or an account configuration.

| Case | Audience and intended quantity | Tier configuration | Unit sale price | Contribution before fee credit | Decision |
|---|---|---|---:|---:|---|
| A | Consumer, two units of A | 5% reduction from $20 | $19.00 | $4.00 | Price-floor check passes; fee candidate after transition if otherwise eligible |
| B | Consumer, two units of A | Fixed price $5 | $5.00 | -$10.00 | Block the submission; not interchangeable with 5% |
| C | Business, two units of A | 3% reduction from $19 | $18.43 | $3.43 | Price-floor check passes; effective reduction from $20 is 7.85%, not 3% |
| D | Consumer, one A and one B | Illustrative cross-ASIN basket promotion gives 5% on each | $19.00 each, assuming both base prices are $20 | $4.00 each | Price-floor check passes; no same-ASIN multi-unit basis for this fee check |
| E | Consumer, two units of A | 3% reduction from $20 | $19.40 | $4.40 | Price-floor check passes; 5% fee threshold not met |
| F | Business, two units of A | 5% reduction, business base absent from export | unknown | unknown | Do not submit or substitute the public price |

The applicable calculated reduction for case C is 1 - 18.43 / 20 = 7.85%. The contribution amounts here omit any unconfirmed credit; even a nominally eligible offer is not proof that a credit posted.

## What to verify before approving a change

1. Match seller-owned offer, marketplace, currency, audience, packaging and quantity tier. Retain the exact configuration revision and distinguish a percentage reduction from a fixed unit price.
2. Recalculate each tier using its actual reference price. Check the maximum effective reduction and seller-approved minimum contribution after all applicable costs. Reject incomplete or invalid inputs rather than defaulting them to zero.
3. Group order items by the actual child ASIN. Two different variants purchased together do not establish two units of a single ASIN. Keep the customer's promotional discount separate from the seller's fulfillment-fee calculation.
4. Verify the policy effective date, size band, eligible promotion type and actual fee estimate. Reconcile final order fees independently after fulfillment. Do not use an advertised average savings figure as the credit for a particular product.
5. Review the actual saved configuration and eligible audience before approving activation. Never use public observations of mispriced third-party inventory to exploit a seller's mistake.

[TubeText Amazon Product Search](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) documents listing observations including ASIN, price, list price, coupons and optional seller details. They may aid an authorized public price comparison, but cannot prove the seller's private bulk-tier configuration, organization-specific prices or actual fees. The worksheet is a separate seller-side preflight, not an Actor capability.

No live order, pricing change, account access or paid API run was performed.
