# Keep Amazon FBA New Selection credits out of recurring unit margin

A newly listed product can look attractive when a spreadsheet assumes that an introductory fee credit applies to every unit forever. A new ASIN or an old product in a new color does not itself establish participation or eligibility.

## Verify program version, date and parent ASIN

Amazon's [FBA New Selection overview](https://sell.amazon.com/blog/fba-new-selection-program) describes limited introductory fee credits and storage/return-related benefits for qualifying products, a Seller Central product search and an enrollment/savings dashboard. The [2026 program help page](https://sellercentral.amazon.com/help/hub/reference/external/GB36EVK8V94P8J5D?language=en_us), indexed December 29, 2026, describes the updated version and parent-ASIN eligibility, while other older program pages use different definitions. Don't combine the older eligibility rule, a new campaign offer, and a different market's credit schedule. Verify the version applicable to the account, the exact parent and child ASINs, first qualifying inbound date, inventory/sale windows, caps, and whether another incentive is applied first using the authorized Seller Central dashboard. A public new-release badge or first observed offer is not this evidence.

## Forecast steady-state and temporary outcomes separately

Suppose you already know the base per-unit margin before introductory credit is $2 at the expected selling price, after your modeled ordinary costs (e.g. variable cost, referral and fulfillment). This synthetic example assumes a seller's hypothetical confirmed benefit of $1 per qualifying unit for a **maximum of 100 sold units** during an eligible period. This is not an Amazon rate card.

| Scenario | Units sold | Confirmed eligible units | Ordinary contribution | Assumed one-time credit | Combined contribution |
|---|---:|---:|---:|---:|---:|
| Introductory lot | 80 | 80 | $160 | $80 | $240 |
| Larger introductory lot, cap reached | 150 | 100 | $300 | $100 | $400 |
| Later replenishment, no credit | 150 | 0 | $300 | $0 | $300 |

The $3 effective contribution on the first row does not carry over to replenishment. At 150 units, treating each unit as $3 would overstate combined contribution by $50 even if all first 100 units qualify. If eligibility is unknown, forecast the no-credit baseline and display potential upside separately, rather than treating it as money received. Don't multiply a cap for each color or size if it is applied to their shared parent. Reconcile actual credits and allowed combinations against the account's transactions before treating them as realized margin.

## Use the public shortlist as input, not a rebate calculator

The [TubeText Amazon Product Scraper](https://apify.com/tubetext/amazon-product-search-scraper) documents public product information from keywords or ASINs, including price, sales signals and optional details. Use the marketplace and ASIN, exact buyable variant, observation time and offer context to build a shortlist. Collect your own authorized program dashboard evidence separately. The public listing cannot tell you a seller's eligibility date, inventory history, rebate amount, expenses, net profit or whether a fee credit has actually posted. If the parent relationship is uncertain, hold the rows for review before allocating any benefit.

Only compare profitability after including ordinary storage, fulfillment and other recurring expenses, expected returns, taxes, ads and actual costs, not just the introductory lot's cash flow. The figures here are synthetic and no Actor was run. Consult [current Actor pricing](https://apify.com/tubetext/amazon-product-search-scraper/pricing) for data collection charges; use Amazon's account-specific program terms and actual fee records for seller benefits.
