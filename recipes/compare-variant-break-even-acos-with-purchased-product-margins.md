# Compare variant break-even ACOS with the margins of the products actually purchased

A parent listing or portfolio can show a respectable advertising cost of sales while one variant loses money. A [public seller discussion](https://www.reddit.com/r/AmazonFBA/comments/1yu4ziz/10_months_in_on_fba_and_still_in_the_red_what/) reports different margins for two variants and asks whether paid ad management is worthwhile. That seller's experience is not independently verified. This guide uses entirely fictional figures to show a decision-support calculation.

## 1. Keep the numerator and denominator aligned

[Amazon Ads' ACOS explanation](https://advertising.amazon.com/library/guides/acos-advertising-cost-of-sales) links break-even ACOS to margin; its [budget guide](https://advertising.amazon.com/library/guides/advertising-budget) defines ACOS using advertising spend divided by attributed sales revenue. For a simple contribution model where the sold products and counted revenue align:

- Pre-ad contribution = matched sales revenue minus product cost, fulfillment, marketplace/payment fees, discounts or refunds not already netted from revenue, and attributable return/other variable costs.
- Contribution break-even ACOS = pre-ad contribution / matched sales revenue.
- Contribution after advertising = pre-ad contribution minus matched ad spend.

A positive answer is contribution, not full net profit. Use actual seller-authorized revenue and costs on the same units and time/attribution basis; don't charge returns and discounts twice. Keep fixed management/software charges and any other overhead separate. If attributed revenue is zero, ACOS is undefined (but nonzero spend is still a cost); if a cost is missing, do not assume zero.

## 2. Compare each variant, not only a pooled campaign

Fictional example, USD, all sales in this table attributed to ads and the same variant as advertised, with no cross-product sales:

| Variant | Units | Matched sales | Cost before ads | Pre-ad contribution | Ad spend | ACOS | Break-even ACOS | Contribution after ads |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A | 50 | $2,000 | $1,800 | $200 | $300 | 15% | 10% | -$100 |
| B | 50 | $3,000 | $2,100 | $900 | $600 | 20% | 30% | $300 |
| Combined | 100 | $5,000 | $3,900 | $1,100 | $900 | 18% | 22% | $200 |

A has lower ACOS than B but loses contribution because its margin is much lower. The combined contribution is $200; hypothetical separate paid management of $250 alone would make the period result -$50 before any other overhead. Neither an attributed contribution surplus nor a low ACOS proves incremental sales. If the management cost is already included in cost, do not subtract it again.

Total advertising cost relative to all sales, including organic sales, is a different metric. Don't compare that denominator directly against only the ad-attributed sales or treat organic revenue as proof of incremental ad impact.

## 3. An advertised variant may not be the purchased variant

[Amazon Ads' attribution documentation](https://advertising.amazon.com/help/GX7KDKHMWQYMJ385) explains that sales credited to a featured item may include other products. Its [advertised product report](https://advertising.amazon.com/help/GYNVHW8R4QPYUS9H) distinguishes sales for the promoted SKU from other attributed sales where applicable.

Separate fictional campaign example: A is advertised, $100 is spent, attributed sales are $400 for purchased A and $600 for purchased B. Assuming matching actual pre-ad contribution margins of 10% and 30%, the contribution attributable to those recorded purchases is $40 + $180 = $220 before ads, $120 after deducting the $100 once. Applying A's 10% margin to the full $1,000 would incorrectly yield $0 after ads.

Use the purchased product's own contribution and keep spend at its actual reporting scope. If product attribution cannot be resolved, leave the exact variant profitability unknown rather than fabricating an allocation. Close the chosen reporting window and reconcile refunds/adjustments to authorized merchant records. Attribution is not the same as causation.

## 4. Where public catalog data fits

The [TubeText Amazon Product Search output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) documents price, marketplace, ratings count, optional star distribution and a limited visible review sample among other listing fields. These can inform an authorized competitive price or product research shortlist. A public price is not the seller's realized order revenue or cost. Ratings without written comments cannot establish a complaint reason, and sampled text cannot represent all customer experiences. Use authorized return and feedback records to investigate a reported issue, without inferring that a given rating caused a return or asking reviewers to alter feedback.

The Actor does not supply a seller's private ads, contribution, costs, refunds, attribution breakdown or management bill. The calculations are external to the Actor and no advertising decisions, campaign changes, product scraping or live merchant access occurred.

*TubeText Labs · Synthetic calculation example, not a forecast or a profitability guarantee. Product usage may incur fees.*
