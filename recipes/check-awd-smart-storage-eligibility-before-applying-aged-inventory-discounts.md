# Check AWD Smart Storage eligibility before applying an aged-inventory discount

The advertised discount for Amazon Warehousing and Distribution (AWD) does not automatically apply to every unit stored there. Before ranking sourcing opportunities, separate a SKU's storage age, location, pricing program and actual eligibility.

## Two eligibility conditions, not one

Amazon's published US AWD fee schedule describes Smart Storage as conditional on both:

- At least 70% of the SKU's units sent to fulfillment centers via AWD automatic replenishment in the preceding 90 days.
- At least 70 combined historical days of supply across AWD and FBA. Calculate average daily combined inventory divided by average units shipped per day from FBA for the 30-day and 90-day windows; use the higher valid value.

The schedule says Amazon assesses eligibility on the 25th of the preceding month and updates the dashboard by the 28th. Check the actual recorded eligibility for the intended billing month. A missing metric, zero shipment denominator or stale report is not permission to assume qualification. Do not average the two windows or use advertised monthly sales as your own shipment denominator.

For US AWD inventory over 365 days old, the announced aged rate takes effect March 1, 2027. The base schedule applies a higher rate to old inventory. Smart Storage and qualifying Amazon Managed discounts may still apply to the appropriate age tier; use the applicable published rate card rather than stacking discounts.

### Synthetic eligibility rows

| SKU | Auto-replenished / all units to FBA, trailing 90 days | 30-day combined supply | 90-day combined supply | Modeled eligibility before dashboard check |
|---|---:|---:|---:|---|
| A | 70 / 100 = 70% | 60 days | 72 days | Meets both criteria |
| B | 69 / 100 = 69% | 80 days | 75 days | Does not meet replenishment threshold |
| C | 80 / 100 = 80% | 69 days | 65 days | Does not meet supply threshold |
| D | 90 / 100 = 90% | unavailable | unavailable | Unknown; no unverified discount |

For A, the higher value is 72, not the average 66. If an eligible SKU's 30-day average inventory is 300 units and its daily FBA shipments average 5, the short-term supply metric is 60 days. Neither the denominator nor the numerator is Amazon-wide product demand.

## Synthetic storage cost after March 1, 2027

Assume a US West Coast AWD location, no reservation or other fee adjustment, 100 cubic feet average inventory in the non-aged tier and 20 cubic feet average in the over-365-day tier. Use rates published in the US AWD schedule as checked December 31, 2026.

| Storage tier | Average volume | Base rate / ft³ / month | Smart Storage rate / ft³ / month | Base amount | Smart amount if confirmed |
|---|---:|---:|---:|---:|---:|
| Non-aged | 100 | $0.57 | $0.51 | $57.00 | $51.00 |
| Aged | 20 | $1.43 | $1.28 | $28.60 | $25.60 |
| Total | 120 | | | $85.60 | $76.60 |

Modeled monthly difference: $9.00. If all 120 cubic feet were mistakenly valued at the Smart non-aged rate, the result would be $61.20, understating the eligible age-weighted amount by $15.40. Other regions and programs have different rates. This is storage only: replenishment transport, processing, committed reserved volume, FBA charges, capital, returns and inventory write-downs must be accounted for separately.

Do not buy inventory simply to meet the supply threshold. A $9 monthly storage difference is not a justification for tying up additional capital or creating more aged inventory. Check full incremental margin and cost of exit before changing a purchasing decision.

## Reconcile the records

1. Identify the SKU/FNSKU, AWD location, billing month and actual commercial program. Obtain authorized AWD Fee Metrics and Inventory reports, including the as-of date and age buckets. Amazon's documented aging method counts older units as leaving first for age calculation even when the physically shipped ones differ.
2. Keep the 90-day shipment denominator separate from the 30-/90-day combined stock-to-shipments metric. Match report periods and confirm recorded qualification.
3. Keep AWD storage discount eligibility separate from FBA's February 2027 unified storage provision for qualifying auto-replenished FNSKUs. The latter describes a different fee and threshold; do not apply the AWD discount to an FBA storage line or infer both from a single flag.
4. Calculate the applicable age-weighted charges, then reconcile with the actual invoice. Use the latest official account-specific rate and status before committing inventory or money.

[TubeText Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper) supports a permitted public product shortlist. It cannot read AWD balances, private eligibility, inventory aging, actual seller fees, or guarantee the economics of an order. The examples are static arithmetic, not live Actor runs or inventory transactions.

## Primary sources (checked 2026-12-31)

- [Amazon: 2027 US referral and FBA fee changes](https://sellercentral.amazon.com/gp/help/external/201411300)
- [Amazon: US AWD fees, Smart Storage criteria and aged rates](https://sellercentral.amazon.com/gp/help/external/GAYG62Q3MPE6STFS?locale=en-US)
- [Amazon: AWD inventory report and age/eligibility fields](https://sellercentral.amazon.com/gp/help/external/GQ95WW7597USRF5P?locale=en-US)
- [Amazon: new FBA unified storage fee](https://sellercentral.amazon.com/help/hub/reference/external/GVZX6EAEL2KZ3SGA?locale=en-US)
