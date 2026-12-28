# Check US FBA's 2027 oversize handling flags before ranking sourcing candidates

A public product price and a product's unboxed dimensions are not enough to estimate its fulfillment cost. This matters especially when comparing flat furniture panels, framed goods and other unusually shaped packages ahead of the 2027 US fee changes.

## Keep the measurements and fee dates separate

For each candidate capture the marketplace, ASIN and exact sellable configuration (for example, a single item versus a set), the fully packaged **sellable unit's** external measurements and weight, how those measurements were obtained, and the fee schedule's effective date. The supplier's inbound carton holding several sellable units is a different package. Neither it nor the bare product measurements should be substituted for the packaged sellable unit.

Amazon's indexed [US oversize handling fee guidance](https://sellercentral.amazon.com/help/hub/reference/external/G7BWWPF848CW9DGH?itemid=202128960&locale=en-us), checked December 28, 2026, describes changes effective January 15, 2027. For items already confirmed to be in a qualifying oversize tier, sort the three packaged measurements in descending order (inches). The flat-product condition is shortest < 4 and middle >= 25. The overhang condition is middle > 43. Test both independently because a package can trigger both.

Check the [US FBA fee schedule](https://sellercentral.amazon.com/help/hub/reference/external/GABBX6GZPA8MSZGW?itemid=211&locale=en-us) for the applicable date as well: Amazon announced updated large-oversize rates for January 15 and updated small- and medium-oversize rates for February 17, 2027. It is not one uniform switchover for every fee. These Seller Central documents may need sign-in for the latest details. Verify the actual tier, exceptions and rates before using the figures in a purchasing decision.

## Fictional boundary-check table

Assume the oversize eligibility is already established separately. These are only dimension flags, not actual fee quotes. All three measurements refer to the sellable unit package.

| Candidate | Package sides (inches) | Flat flag | Overhang flag |
| --- | --- | --- | --- |
| A | 70 × 24.9 × 3.9 | No | No |
| B | 70 × 25.0 × 3.9 | Yes | No |
| C | 70 × 44.0 × 4.0 | No | Yes |
| D | 70 × 44.0 × 3.9 | Yes | Yes |
| E | 70 × 43.0 × 4.0 | No | No |
| F | 70 × unknown × 3.9 | Unknown | Unknown |

Don't round 24.9 to 25 or 3.9 to 4 before evaluating the condition. Sort sides before assigning the shortest/middle roles. If the available dimensions belong to the unboxed product or inbound master carton, mark the flags unknown until you have the correct package.

Example planning sensitivity: the indexed new US fee table lists $10.48 and $3.45 for the two respective handling additions in the Long oversize tier. **If** the account's verified tier and fee-date rules correspond to that exact row and an otherwise qualifying order triggers both, budget $13.93 in these two additions per unit, or $1,393 for 100 such units. Do not use this as the total fulfillment fee or as an estimate for candidate D without determining its actual tier. Base fulfillment, any other applicable fees, inbound freight, storage, taxes and selling costs remain separate. Historical payments before the relevant effective date must not be reconstructed with the upcoming table.

## Workflow for an actual product decision

1. Start from a candidate ASIN and listing specs, and mark missing or ambiguous dimensions.
2. Obtain the correct packaging specifications or measure a packaged sample. Keep source and measurement date in the sheet. Check measurements again after a packaging or set-count change.
3. Use Amazon's [Revenue Calculator and fee-estimate guidance](https://sell.amazon.com/pricing/estimate) for the relevant marketplace and fee date, and the seller's own Fee Preview report for the inventory already in FBA. Use the actual Payments records to check billed fees, not a public detail-page price. Request review through Seller Central when measured data and assessed fees disagree.
4. Compare selling price minus **all** expected costs, and test the sensitivity to uncertain measurements and changed fee dates. Don't rank a candidate as profitable just because its public price is high.

[TubeText Amazon Product Search](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) documents ASIN, displayed price, marketplace and an optional product specification table. On permitted sources these fields can help assemble a shortlist, but the schema does not guarantee FBA package measurements, current seller-specific fee tiers or actual fee records. Use the seller-authorized data and Amazon's own tools for the cost assessment.

Static worked example from TubeText Labs; no Amazon account access, product run, fee simulation service or shipment was performed.
