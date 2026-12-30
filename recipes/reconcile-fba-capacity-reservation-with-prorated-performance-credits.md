# Reconcile FBA capacity reservations with prorated performance credits

A good-looking product shortlist is not a reason to reserve warehouse capacity. In Amazon US FBA, an approved capacity increase and its subsequent performance credits belong to the seller account, storage type and reservation period. Keep those costs distinct from SKU sourcing costs and ordinary fulfillment and storage fees.

## Estimate the actual exposure

Amazon's US Capacity Manager guidance describes requests for future periods with confirmed or estimated limits. The maximum fee is specified per cubic foot, but the granted rate may be lower, including adjustments under its lowest-fee guarantee. A grant may allow shipments before the requested month; those early-access grants are not included in that month's credit ratio. Not using granted space does not by itself remove the fee.

For a single grant in a period, using a confirmed unchanged base limit and no other overlapping grants:

- Reservation exposure = granted cubic feet × granted fee per cubic foot.
- Qualifying revenue = actual FBA sales on units shipped in that period, in the relevant storage type × grant / total applicable capacity.
- Modeled performance credit = qualifying revenue × 15%, limited to offsetting the reservation fee.
- Remaining reservation charge = max(0, reservation exposure − modeled credit).

Do not multiply all store revenue by 15%. Amazon excludes MCF sales from the credit calculation. Verify the private Capacity Manager preview and final fee postings rather than treating the illustrative arithmetic as a seller-specific invoice. For overlapping grants or later limit changes, use the account's actual applicable figures instead of blindly summing these examples.

## Worked example (invented USD figures)

| Item | Value |
|---|---:|
| Base limit, standard size | 800 ft³ |
| Granted increase | 200 ft³ |
| Granted unit fee (not a general Amazon rate) | $2.50/ft³ |
| Same-category eligible FBA sales shipped during requested month | $9,000 |
| Other-storage FBA sales | $6,000 |
| MCF sales | $3,000 |

The applicable share is 200 / 1,000 = 20%. The grant costs up to $500 in this example. Qualifying revenue is $9,000 × 20% = $1,800, yielding $270 in modeled credits and $230 in remaining reservation charges. A $500 offset requires approximately $16,666.67 of same-storage FBA sales within that period under the same assumptions. Applying 15% directly to the full $18,000 would incorrectly imply a fully offset reservation.

Compare the remaining charge against expected **incremental contribution**, not gross sales. A hypothetical $160 extra contribution before the remaining reservation charge yields −$70 after that charge; a hypothetical $350 yields $120. Even a full offset of the reservation fee does not erase product acquisition, standard FBA storage/fulfillment costs, returns, ads or taxes. If no qualifying sales occur, the modeled remaining charge is $500 even when the space is unused.

## Public product evidence versus seller-account evidence

The [TubeText Amazon Product API](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) publishes ASIN, current price, currency, marketplace and a public past-month purchase signal when available. Optional details include seller and product specifications. These fields support a dated shortlist of comparable products; they do not identify your own shipments, net realized sales, eligible storage types, capacity utilization, approved grant rates or account credits. Do not substitute a product's public purchase badge for the seller's qualifying FBA shipment revenue.

Use authorized Capacity Manager and sales/fee reports for the second ledger. This guide is static educational analysis using invented data; no actor run, reservation, shipment, seller-account access or fee quote is represented.

US sources checked 2026-12-30: [FBA capacity limits](https://sellercentral.amazon.com/help/hub/reference/external/GAFNWEYTJUV2GBFC?locale=en-us), [Capacity Manager: reservation and performance credits](https://sellercentral.amazon.com/help/hub/reference/external/GM6SJGQDA625AUCJ?locale=en-AU) (page identifies US applicability; search-indexed account help may require sign-in), [Amazon announcement](https://sell.amazon.com/blog/announcements/fba-capacity).
