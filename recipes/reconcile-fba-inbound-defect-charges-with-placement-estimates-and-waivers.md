# Reconcile FBA inbound defect charges separately from placement estimates

A public product-price shortlist cannot tell you what Amazon will charge for a particular inbound shipment. The shipping plan may show a placement estimate, then receiving records and inbound compliance can change the final billing.

Amazon's [2026 US fee update](https://sellercentral.amazon.com/help/hub/reference/external/G201411300?locale=en-AU) announced that applicable missing, abandoned or misrouted shipments under the new policy would receive one inbound defect fee instead of the previous combination of placement and defect fees, effective January 15, 2026 unless otherwise specified. The announced average is not a universal per-unit rate. The [inbound defect fee page](https://sellercentral.amazon.com/help/hub/reference/external/GL5XA3MNXAJKJE8E?sf11957953=1) lists size/weight-dependent charges, and the [placement service fee page](https://sellercentral.amazon.com/help/hub/reference/external/GC3Q44PBK8BXQW3Z?locale=en-us) distinguishes planned placement from received quantities and compliance issues. Verify the effective fee schedule and actual shipment details in your own authorized Seller Central account, especially for a different year or marketplace.

## Static two-shipment example

All numbers and rates below are fictional. Assume the applicable 2026 policy has been verified for these two different shipments and no other fees apply.

| Shipment | Units | Estimated placement | Confirmed applicable billed line | Expected amount |
|---|---:|---:|---|---:|
| A, received as planned | 400 | $0.30 per unit | placement at $0.30 | $120 |
| B, confirmed covered inbound defect | 100 | $0.30 per unit | single defect charge at $0.60 | $60 |

Original estimate for these 500 units was $150. Modeled final amount is $180, an increase of $30. Stacking the old placement estimate for B ($30) on top of its final defect charge would inflate the result to $210, unless distinct applicable fees or units justify the extra line. If actual transactions show $210, flag $30 for reconciliation; don't label it an automatically approved refund. Matching the total alone is insufficient.

If Amazon receives only 385 units on A and the verified charge is $0.30 on each received eligible unit, its actual placement is $115.50, not $120. The other 15 units are a receiving discrepancy for investigation, not automatically reimbursed inventory. With B's $60 charge, total becomes $175.50 in that alternate scenario.

## Defect flag, billed charge and posted reimbursement

Amazon's [shipment noncompliance documentation](https://sellercentral.amazon.com/gp/help/external/LMEBQLNBY97ANYY) describes a temporary peak-season rule for certain international multi-destination shipping plans created from August 1 through November 30, 2026: the remaining shipments have a longer arrival window, with qualifying deleted/abandoned defect fees waived even if a dashboard flag remains. It also describes reimbursement for eligible already billed fees. Do not apply the exception to all domestic shipments, all plan dates, or every defect type.

Suppose B qualifies for a waiver, $60 is billed, and a matching $60 reimbursement later posts. Ledger:
- Before reimbursement posts: $180 billed, $60 pending, effective paid charges $180.
- After matching reimbursement posts: $120 net billed for these two shipments.
- If the system never billed B because it was waived: $120 billed and no refund to count.
- If B's eligibility is unverified: no assumed $60 reduction.

A warning on a shipment performance screen, a pending support response and a settled credit are three different evidence states.

## What to preserve in your sourcing model

Record the marketplace, effective fee date, plan ID, shipment ID, SKU/FNSKU, planned location, actual inbound region, quantity shipped and received, defect type/status/notification date, fee tier, invoice line ID and amount, and matching reimbursement ID/amount if posted. Keep freight, preparation costs and the actual product cost separate. Use transaction and fulfillment reports rather than a public listing to determine the charge. Amazon's inbound defect guidance also describes an investigation process for incorrectly assessed fees, with timing conditions; check the official terms and your own notice rather than assuming approval.

When modeling margins, report estimated placement before receiving, then reconcile actual costs and refunds by shipment. Do not count a reimbursement twice, treat pending inventory as recovered, or apply an average fee to every size tier.

## Where TubeText fits

[TubeText Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper) can collect public product observations such as ASIN, price, rating, sales signal and optional details where shown. [TubeText Alibaba & Yiwu Supplier Finder by Image](https://apify.com/tubetext/alibaba-yiwu-image-search) provides candidate supplier price/MOQ observations for authorized product photos. Join these shortlists to your own verified procurement and inbound records to estimate margins more responsibly.

Neither Actor can determine your actual shipment plan, shipment compliance, FBA fee line, waiver eligibility or posted reimbursement. Public sales signals are not your own units sold. This guide is a static synthetic ledger, not a live Actor run, a real fee dispute, an actual shipment or a refund guarantee. Follow the current official fee schedule and marketplace terms.
