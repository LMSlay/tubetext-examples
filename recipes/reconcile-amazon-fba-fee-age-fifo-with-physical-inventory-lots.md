# Amazon FBA: keep fee-age FIFO separate from the physical lot shipped

A supplier replacement batch can arrive while older stock is still on hand. A sale can reduce the age of the inventory used in Amazon's fee calculation even if the physical unit shipped came from the newer batch. Do not use the fee-age balance as proof that customers received the newest or oldest packaging.

## Worked January 2027 example (US, fictional)

Amazon's US [aged inventory surcharge guidance](https://sellercentral.amazon.com/help/hub/reference/external/GJQNPA23YWVA4SBD?locale=en-US) describes a first-in-first-out age calculation across its fulfillment network. It also describes the monthly 15th-day snapshot and the fee changes taking effect in February 2027. The following example is limited to the January 15 regime, before that change.

Assume a single eligible inventory pool and 0.20 cubic feet per unit. The ages shown are already measured as of the January 15 assessment; nothing crosses a tier within this example. Assume no returns, transfers, additional receipts or other adjustments.

| Step | Older cohort (220 days) | Newer cohort (30 days) | Total units |
|---|---:|---:|---:|
| Before 25 sales | 40 | 60 | 100 |
| Physical inventory in a hypothetical shipment of 25 newer units | 40 | 35 | 75 |
| FIFO fee-age balance after the same 25 sales | 15 | 60 | 75 |

The physical shipment in the middle row is a stipulated example, not inferred from Amazon's age report.

- The total count agrees: 75 units in each representation.
- Fee-age accounting assigns the 25 reductions to the 40 oldest units. The fee-age balance is 15, not 40, aged units.
- At the example volume, the remaining old fee-age cohort occupies 3 cubic feet. Using the January 211–240-day tier of $1.00 per cubic foot for an eligible non-excluded item, its illustrative surcharge is $3.00, rather than $8.00 derived from the physical lot count. This is **only the incremental aged surcharge**, not total FBA fees.
- Had 45 sales occurred instead, the fee-age example would have 0 older and 55 newer units; an actual physical lot assignment would still need its own evidence.

A receipt count and a shipment count are insufficient to prove which revisions customers actually received. The oldest fee-age inventory could be exhausted while old packaging remains physically present in the network.

## Review your sourcing spreadsheet

1. Keep ASIN-level public price and demand observations separate from seller-authorized inventory and shipment records.
2. Track the fee-age cohorts using the applicable marketplace, inventory key, observation date and fee regime. Reconcile the platform report, not a guessed physical pick order.
3. For physical product revisions, retain supplier lot and applicable traceability evidence, and verify actual shipment/return evidence before drawing customer-level conclusions.
4. Apply accurate packed dimensions, the applicable age/tier, eligibility and fee dates before calculating cost. Account for ordinary storage, fulfillment, returns, procurement and tax separately.
5. For February 1, 2027 onward, review Amazon's [unified storage fee rules](https://sellercentral.amazon.com/help/hub/reference/external/GVZX6EAEL2KZ3SGA?locale=en-US). Do not apply the January snapshot formula unchanged to the new daily age-tier storage calculation.

For the competitor research portion, [TubeText Amazon Product Search](https://apify.com/tubetext/amazon-product-search-scraper) provides public product observations such as price, ASIN, ratings and the displayed recent-purchase signal. Those are not your seller's age report, physical lot identity, exact sales volume or fees assessed. Check the current Store pricing before a new run. TubeText Labs maintains the linked Actor.

This is an educational, synthetic reconciliation, not a shipment inspection, seller-account audit, historical fee invoice or live Actor run.
