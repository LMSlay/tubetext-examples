# TikTok Shop profit: reconcile the ad and affiliate cost before scaling a discounted product

A product can sell quickly while losing money on each order. But a seller can also make a bad decision by subtracting commissions twice because a marketing efficiency ratio already included them. Start with actual authorized settlement and expense records rather than extrapolating from a public product listing.

## 1. Two distinct data layers

- **Public product reference:** [TubeText TikTok Shop Product Scraper](https://apify.com/tubetext/tiktok-shop-product-scraper/output-schema) documents US product, shop and category link inputs; output includes `productId`, `region`, `price` (lowest SKU price), `originalPrice`, `soldCount` (since listing), variant `skuId`/price/stock when available, `freeShipping` and `deliveryDays`. Public price multiplied by cumulative sold count is **not** realized GMV. Free shipping on a listing does not tell you a merchant's actual delivery cost. Use this layer for market and SKU reference only.
- **Authorized finance data:** use the seller's own exported statements, order and SKU detail, adjustments, affiliate expense, ad billing/consumption, sample records, inventory costs and external bills. Retain each original field and date definition. Join by shop, market and source-specific order/SKU/statement or adjustment identity, not by product title or public price. When the evidence cannot identify a specific SKU or creator, leave the cost unallocated.

## 2. Inspect the scope of cost and revenue

TikTok's [December 2026 Affiliate Cost Optimization documentation](https://ads.tiktok.com/resources/help/article/about-affiliate-cost-optimization) distinguishes ordinary ad ROI from the newer combined measure, whose denominator includes both advertising and affiliate cost. It is available only to some advertisers; verify the actual metric in the seller's account. The [Shop Ads commission guide](https://seller-us.tiktok.com/university/essay?knowledge_id=7057402168084270) also distinguishes the applicable creator commission for qualifying ad-driven orders from ordinary commissions; that program's creator compensation is separate from the ad budget.

The [Earnings Analytics Advance guide](https://seller-us.tiktok.com/university/essay?knowledge_id=5126819660465926) notes that channel-attributed GMV can overlap. The same order can be in both channel reports, so do not add those reports as if they were disjoint revenue. Product and LIVE analytics may also exclude certain costs or shop-level adjustments. Align date basis, currency and cost scope before any comparison.

## 3. A $20 listing: synthetic sensitivity example

Assume a one-unit order has a $20 undiscounted price, a $4 seller-funded discount and $16 sales after discount; no refund, tax or subsidy in this example. We assume the listed percentage costs below really apply to that same $16 denominator. These are hypothetical expense amounts, not a claim that TikTok assesses all US orders at these rates.

| Expense | Scenario A: ad-only 25% and separate affiliate 20% | Scenario B: combined ad+affiliate 25% |
| --- | ---: | ---: |
| Net sales | $16.00 | $16.00 |
| Product cost | -$5.00 | -$5.00 |
| Actual seller shipping | -$5.00 | -$5.00 |
| Assumed referral 6% | -$0.96 | -$0.96 |
| Assumed other confirmed fulfillment fee 3% | -$0.48 | -$0.48 |
| Advertising plus affiliate, counted once | -$7.20 | -$4.00 |
| **Contribution before sample cost and other expenses** | **-$2.64** | **+$0.56** |

Scenario A includes a $3.20 affiliate commission and $4 advertising cost. Scenario B does not establish how the $4 is split; subtracting another $3.20 would double-count part of the assumed combined amount. If the denominator or fee classification is unknown, neither scenario is a verified result.

Seller discounts already reduce the $16 sales subtotal, so subtracting the $4 discount again is incorrect. If the platform funds a promotion or a fee has a different base, use the actual line values rather than these assumed rates.

## 4. Reconcile the statement without deducting fees twice

The [US Settlement Report guide](https://seller-us.tiktok.com/university/essay?knowledge_id=2163045977507636) documents signed sales, shipping, fees and adjustment amounts. In Scenario A, suppose the statement already includes referral, fulfillment, commission and shipping but not the separately billed ad cost. It would show:

$16 - $0.96 - $0.48 - $3.20 - $5 = **$6.36 settlement**.

Subtract the external product cost of $5 and the separate $4 ad bill once, yielding the same -$2.64. Do not additionally subtract costs already included in the $6.36 subtotal. Conversely, if the actual statement includes the ad charge, do not add it again from Ads Manager. Match advertising consumption to bills and credits; cash top-ups are not another copy of consumed advertising expense.

If a $1 reserve is withheld, the hypothetical payout becomes $5.36. That is a timing difference, not an additional $1 operating expense. Preserve holds, releases, cancellations and adjustments with their actual transaction identities. The current settlement documentation distinguishes refunds occurring before and after commission payment to creators; do not assume all returns reverse all commission costs.

## 5. Add sample economics and validate the decision

[Sample Analytics](https://seller-us.tiktok.com/university/essay?knowledge_id=8670842792888078) supports creator/product breakdowns with estimated sample costs. For real contribution, record sample inventory cost, unreimbursed postage and confirmed reimbursements. Use actual free versus refundable sample records. If a logistics deduction is already on the statement, don't count it twice.

For example, an extra $5 external free-sample inventory cost allocated across four eligible orders adds $1.25 per order; Scenario A falls to -$3.89 before overhead. If there are zero eligible orders the cost is still incurred; report unallocated cost rather than dividing by zero. Choose and document the allocation window; do not force an unproven creator match.

As a final check, confirm gross sales, signed discounts/refunds, actual charge entries, statement net, reserve delta and payout independently. Keep separate contribution and cash views. Include labor, returns, external software and fixed expenses before describing an accounting net profit. A missing cost must not silently become zero.

Ten synthetic arithmetic/reconciliation assertions were checked locally. No actual order, platform report, token, Actor run or advertising account was accessed for the example. The result illustrates a reusable diagnostic, not a claim about a real merchant or a guarantee of profitability.
