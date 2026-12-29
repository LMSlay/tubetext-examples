# Check Amazon low-price FBA fee eligibility before ranking products

A sourcing spreadsheet that sorts every product below $10 ahead of products at $10 can be misleading. The under-$10 fulfillment tier is not universal, and the fulfillment fee is only one part of a seller's cost.

## What to keep in separate columns

- Marketplace, ASIN, condition, seller and observation time; keep the actual offer price separate from the list price, coupon and price range.
- Seller's **effective fee date** and authoritative fee category, not just the consumer-facing category label.
- Packaged size tier, measured shipping weight, fulfillment method and whether the seller's own offer qualifies for the rate.
- Referral fee, fulfillment fee, cost of goods, inbound costs, returns allowance, advertising and other expenses, with clear known-versus-estimated flags.

[Amazon's US FBA fee guide](https://sell.amazon.com/blog/fba-fees-guide) explains the notes about size, weight and low-priced fulfillment. [Amazon's 2027 fee-change announcement](https://sellercentral.amazon.com/help/hub/reference/external/G201411300?itemid=23011&locale=en-us), as indexed on December 29, 2026, describes upcoming category-specific exclusions, so do not treat a below-$10 price as sufficient eligibility or apply a future schedule to current shipments. The official [low-price rate page](https://sellercentral.amazon.com/help/hub/reference/external/GMUTB89XM7AATPR3?locale=en-us) and [fee estimation instructions](https://sell.amazon.com/pricing/estimate) are the authority; use Seller Central's applicable date and account-specific Fee Preview or Revenue Calculator if the public page requires sign-in.

## Worked example (illustrative, not Amazon's actual charged rates)

Suppose the seller's verified price is $9.99 or $10.00, the hypothetical referral rate is 15%, landed unit cost $3, ads $0.70 and other allowance $0.40. Assume a sample low tier of $3.00 and ordinary tier of $3.86 (these are invented rates, not a fee quote).

| Offer | Eligible for illustrative low tier? | Illustrative fulfillment | Contribution per unit before omitted costs |
|---|---|---:|---:|
| $9.99, category confirmed eligible | Yes | $3.00 | $1.39 |
| $10.00, same conditions | No | $3.86 | $0.54 |
| $9.99, category excluded | No | $3.86 | $0.53 |
| $9.99 observed, seller's category or fee date unknown | Unknown | Unknown | Unknown |

The formula is seller's own price minus referral fee, fulfillment fee, landed cost, ads and allowance. This example is not a suggestion to change prices: unit demand, category-specific referral rates, refunds, storage, tax, discounts and other fees may change the actual outcome. Don't subtract a coupon shown to a shopper from the seller's fee basis without checking the real transaction and applicable rule.

## Use a public product shortlist without turning it into a seller ledger

The [TubeText Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper) documents keyword and ASIN/product-link inputs, public price/list price/coupon information, and optional seller and product details. Save an observed offer with marketplace and time. Then join your own seller's Fee Preview or approved estimate per ASIN, offer, packaging and applicable fee date. Compare contribution only where the fee and cost fields are populated, mark unknown rows for review, and refresh the fee data when the schedule changes. A public product category, public seller or monthly purchase signal cannot prove seller-specific fee eligibility, unit sales, settlement or margin.

Use the [current Actor pricing page](https://apify.com/tubetext/amazon-product-search-scraper/pricing) for collection cost, including relevant start and detail events; public product observations are not private seller data. No Actor was run here. The example uses synthetic values only.
