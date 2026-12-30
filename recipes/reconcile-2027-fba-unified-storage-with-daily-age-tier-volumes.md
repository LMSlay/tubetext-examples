# February 2027 US FBA unified storage fee: keep daily age buckets in the cost model

A public Amazon price and a promising demand signal are not enough to estimate the cost of keeping units in FBA. An inventory lot can cross an age band during a month. Changing the rate table without changing the underlying inventory assessment can produce an incorrect storage estimate.

Amazon's [2027 US fee announcement](https://sellercentral.amazon.com/seller-forums/discussions/t/bc3deccc-28c6-47c1-ade3-9fbed1f29316) announces a unified storage structure effective February 1, 2027, replacing the old utilization surcharge and incorporating age-dependent storage charges. The [new US storage fee schedule](https://sellercentral.amazon.com/help/hub/reference/external/GVZX6EAEL2KZ3SGA?locale=en-US) describes average daily volume within each age tier, calculated by FNSKU. In contrast, the [old aged-inventory surcharge schedule](https://sellercentral.amazon.com/help/hub/reference/external/GJQNPA23YWVA4SBD?locale=en-US) uses a mid-month assessment. The old components remain relevant to earlier fee periods, not an automatic extra line on the new unified fee.

The detail page may require an authorized Seller Central session; the figures below come from the published US schedule indexed as of December 30, 2026. Recheck the current schedule and actual account for the assessment period before relying on them.

## Fictional off-peak example

For February 2027, assume one ordinary US standard-size, non-dangerous FNSKU not in a clothing or accessory exception, no AWD or program waiver, and a packed volume of 0.03 cubic foot per unit. Average units are synthetic daily age-tier averages, not the stock on a single date.

| Age | Average units | Volume (ft³) | Rate or calculation | Modeled charge |
|---|---:|---:|---|---:|
| 0–180 days | 120 | 3.60 | $0.78 × 3.60 | $2.808 |
| 181–210 days | 60 | 1.80 | $2.78 × 1.80 | $5.004 |
| 366–455 days | 20 | 0.60 | greater of $7.68 × 0.60 or $0.78 × 0.60 + $0.30 × 20 | $6.468 |

The last row uses the per-unit alternative because $6.468 exceeds $4.608. Modeled total is $14.28, compared with $4.68 if every cubic foot were incorrectly valued at the youngest tier. Simply adding a separate legacy aged surcharge to the new amount would also be incorrect.

This example intentionally holds all other age buckets at zero and rounds only at the end. Actual invoicing can differ because of age, category, size tier, measured packed volume, daily movement, billing precision and eligibility. The new schedule also describes an AWD auto-replenishment condition for the lowest rate on qualifying FNSKUs; don't assume eligibility from the fact that a seller uses AWD.

## Reconcile the month

1. Start with your authorized daily inventory age and packaged-volume records by FNSKU. Accumulate the relevant daily volumes and unit counts by age bucket, with the actual month length; never substitute a single end-of-month stock figure for the average.
2. Identify period, marketplace, standard/oversize classification, dangerous-goods status, product category, and actual program eligibility. Keep the original measurement and a copy of the applicable schedule.
3. Calculate the unified age-tier charges and separately retain the older-period ledger for bills posted later. Where the new schedule uses a greater-of formula, include the relevant unit-count branch.
4. Compare with the authorized monthly fee statement and distinguish modeled charges from actual debits. Keep removal, inbound, fulfillment and other expenses separate. A public price or bought-in-past-month label is not your inventory or sell-through denominator.

The [TubeText Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper) has [documented public product fields](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) useful for a permitted product shortlist (price, identifier and visible demand signals). It does not read your account inventory-age ledger, current FNSKU exemptions or private fees, and cannot promise a profit. This is a static arithmetic illustration: no Actor, shipment, disposal or real seller fee was tested.
