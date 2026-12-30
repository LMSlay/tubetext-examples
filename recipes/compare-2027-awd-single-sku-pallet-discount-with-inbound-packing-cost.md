# Compare 2027 AWD single-SKU pallet discounts with inbound packing costs

A 40% processing discount does not mean that sending inventory to Amazon Warehousing and Distribution (AWD) costs 40% less overall. Before comparing supplier quotes, distinguish processing units (boxes), pallet eligibility, additional preparation costs, and the actual receipt and billing record.

## Verify the eligible inbound route

Amazon's indexed [2027 US fee announcement](https://sellercentral.amazon.com/help/hub/reference/external/G201411300?locale=en-US) describes a $1.55-per-box AWD processing rate from February 1, 2027. The indexed [West Palletizable region guidance](https://sellercentral.amazon.com/help/hub/reference/external/GMQYBX2G2W33MDDJ?locale=de-DE%3Fref_%3Dsdde_soa_gs_faq_pcp) and [AWD fee table](https://sellercentral.amazon.com/help/hub/reference/external/GAYG62Q3MPE6STFS?locale=en_AU) describe the eligible U.S. West region promotion through December 31, 2027:

- Standard inbound: $1.55 per box.
- Eligible floor-loaded West shipment: $0.39 discount per box, resulting in $1.16 per box. At least 70% of shipment volume must meet palletizability criteria.
- Eligible pre-built single-SKU pallet shipment: $0.62 discount per box, resulting in $0.93 per box. Every pallet must be single-SKU and the pallet template and eligible region must apply; loose boxes and mismatched shipments may disqualify the discount.

Do not round the floor-loaded rate to $1.1625 and multiply that instead of the published $1.16. The discount is shown after qualifying receipt rather than a guarantee at sourcing time. Direct Seller Central help retrieval required sign-in at the time of this writing, so these figures are from the indexed official text and must be rechecked in the seller's actual shipment workflow. Confirm the applicable effective date, region, facility and booking before relying on them.

## Compare the same units and the incremental costs

Fictional case: the buyer needs 100 boxes, 24 units per box (2,400 units), with the same eligible merchandise. Assume both West shipments have been accepted as eligible for their respective rates.

| Inbound plan | Processing before credit | Expected eligible discount | Net inbound processing | Additional preparation | Combined subtotal |
| --- | ---: | ---: | ---: | ---: | ---: |
| Standard | $155 | $0 | $155 | $0 | $155 |
| Eligible floor-loaded | $155 | $39 | $116 | $0 | $116 |
| Eligible single-SKU pallets | $155 | $62 | $93 | $30 | $123 |

The pallet plan has $23 less processing expense than the floor-loaded plan, but the $30 additional preparation cost makes it $7 more expensive for this shipment. Against the standard plan, the pallet plan would save $32 in this narrow subtotal.

The incremental pallet preparation break-even against already eligible floor-loaded shipment is $23, or $0.23 per box. The break-even versus standard inbound is $62 before other incremental costs. If floor-loaded volume is only 69% palletizable, do not use its discount. If the pallet route is not accepted, budget the base processing charge rather than counting an unearned credit.

These are *inbound processing and incremental preparation* subtotals only. Add separately the supplier product cost, inbound freight, duties where applicable, handling, storage, subsequent outbound processing and transportation from AWD, fuel surcharge if applicable, and FBA seller fees. The promotion does not discount those charges merely because the cartons are on pallets.

## Reconcile expected and realized credits

Record the exact SKU/ASIN/FNSKU mapping, carton quantity, units per carton, pallet template, volume by palletizable SKU, facility, arrival date, received quantities, booked charge, and actual monthly processing-fee credit. A purchase order for 100 boxes is not evidence that 100 eligible boxes were received.

For example, a base charge of $155 with no posted credit is a $155 recorded charge, not a $93 recorded charge. Record $62 as a conditional expected discount only while evidence supports eligibility, and reconcile against the report after receipt. If the actual credit does not post, investigate the specific region and booking/receipt mismatch in the seller's authorized records; do not assume that billing is incorrect.

## Where TubeText fits

The [TubeText Amazon product search tool](https://apify.com/tubetext/amazon-product-search-scraper) documents public product pricing, ASIN, and optional public listing specifications. The [Alibaba & Yiwu supplier image search](https://apify.com/tubetext/alibaba-yiwu-image-search) documents similar supplier listings, quoted prices and minimum quantities where available. Use these as shortlist inputs. The seller and supplier must separately confirm actual packed carton volume, pallet count and allowed layout, freight cost, SKU mapping, AWD routing eligibility and fee statements. Neither public data tool establishes an approved warehouse plan or a posted credit.

Static calculation only. No inventory reservation, shipment, seller-account action, live Actor run or actual charge was made.
