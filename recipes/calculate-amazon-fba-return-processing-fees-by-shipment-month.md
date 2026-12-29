# Estimate Amazon FBA returns processing fees by shipment month, not pooled return rate

Two summer shipment cohorts can have almost the same combined return rate as a category threshold, yet the excess returns in one month can still incur a meaningful cost. A sourcing shortlist based only on public prices and reviews cannot tell you that cost.

## Identify the fee rule before comparing products

Amazon's [US returns processing fee help](https://sellercentral.amazon.com/help/hub/reference/external/GZGEQLTM3RZXUV6T?locale=en-US) describes a high-return fee for FBA merchandise outside Apparel and Shoes. It groups physically received returns by the shipment month and the next two calendar months, then charges for units beyond the applicable threshold. The general rule exempts cohorts with fewer than 25 shipped units. The published fee amount depends on size and shipping weight, and thresholds can be revised. Confirm the relevant schedule at the shipment date, fee category, account-specific exceptions and eligibility for any New Selection benefit; do not assume a waiver. [FBA customer returns](https://sellercentral.amazon.com/gp/help/external/G200379860?locale=en-US) describes different treatment for Apparel and Shoes, so this threshold example must not be applied to those categories.

For each exact ASIN and seller's authorized shipment cohort, record:

- Marketplace, fulfillment program, shipment month, shipped units and the authoritative physically returned count attributed to those shipments.
- Fee category, applicable threshold and per-unit charge, with their effective period; use the actual size/weight and Amazon's current rules.
- Whether the cohort's measuring window has ended, exceptions or credits, and the actual charged-unit count and amount from the seller's reports.

Do not mix a physical receipt with the earlier refund or count one returned unit twice. A later month's physical returns can belong to an earlier shipment cohort. If the return-to-shipment mapping, fee category, or schedule is unclear, label the estimate incomplete, not zero.

## Fictional example

Assume a non-Apparel/Shoes product, ordinary US FBA treatment, a made-up 10% threshold, and a hypothetical $2.40 charge for each excess unit. Neither figure is a quote from Amazon. Both shipment cohorts have completed their measuring windows; no benefit or exemption applies.

| Shipment month | Shipped | Received in relevant window | Rate | Units above threshold | Estimated fee |
| --- | ---: | ---: | ---: | ---: | ---: |
| July | 200 | 26 | 13% | 6 | $14.40 |
| August | 200 | 15 | 7.5% | 0 | $0 |
| Combined fees | 400 | 41 | Not a fee calculation | 6 | $14.40 |

For these deliberately whole-number thresholds, estimated excess units are the positive difference between received returns and the month's threshold quantity. Pooling the two shipment months gives 41/400 or 10.25%; incorrectly charging only one excess unit would yield $2.40. It understates the estimate by $12.00. Use the platform's charged-unit calculation for fractional threshold quantities rather than extrapolating a rounding convention from this toy case.

The July window covers July through September and, under the documented schedule, an applicable fee can post in October. August covers August through October. If evaluating August in September, mark the return window open. The accrued/estimated cost and the later payment transaction are not two separate expenses. Reconcile them with FBA Returns, SKU Economics and the actual payment report.

This fee is also not the total economic loss from returns: refunds, inventory value, resale/disposal, fulfillment and any reimbursement or other fees require their own reconciled records. Compare contribution margin using actual net data, not just this screening estimate.

## Where TubeText fits

The [TubeText Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) documents ASIN, public price, rating, rating count, recent-purchase indication and optional product information. That helps shortlist competitor listings and investigate visible price/quality signals; it does not expose a seller's own confidential shipment cohorts or return-processing fee ledger. Never infer a competitor's returns fee from rating count, review sentiment or a displayed recent-purchase label. Use authorized seller records to calculate the seller's own costs, and keep market snapshots separately.

Documentation checked December 29, 2026. Static illustrative calculation only; no seller account, fee quote, paid Actor run or real merchant financial data was used.
