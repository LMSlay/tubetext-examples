# Check a Google Merchant automated-discount floor against your contribution margin

A valid automated discount range does not mean that every allowed price is profitable after all costs. A retailer can use competitor prices for market context while calculating its own acceptable product price independently.

Google's [minimum price attribute documentation](https://support.google.com/merchants/answer/10071801) describes `auto_pricing_min_price`: positive, same currency as the regular price, within the documented range from COGS (if provided) up to 95% of the regular product price. The [automated discounts product setup](https://support.google.com/merchants/answer/16962233?hl=en) describes product-level COGS and minimum prices, and states that product-level settings take precedence when both product detail and group-level settings are supplied. Google uses COGS to estimate gross profit, not necessarily your full contribution after marketing, fulfillment, transaction or return costs.

## Synthetic US product, USD, consistent pretax amounts

Assume the regular product price is $100 and COGS is $60. In our simplified private economic model, other non-percentage variable costs total $10 per item and transaction/channel fees are 5% of the sale price. We require at least $10 of contribution per sale. There is no separate customer shipping charge in this example.

| Candidate product price | Gross profit before other costs | Contribution after modeled variable costs | Meets $10 target? |
| --- | ---: | ---: | --- |
| $75.00 | $15.00 | $1.25 | No |
| $84.21 | $24.21 | $9.9995 | No, before rounding |
| $84.22 | $24.22 | $10.009 | Yes |
| $95.00 | $35.00 | $20.25 | Yes |

Compute the internal threshold as `(60 + 10 + 10) / (1 - 0.05)`, approximately $84.210526. Round **up** to the cent ($84.22) to preserve the unrounded target. The maximum allowed feed floor in this example is $95.00, so $84.22 is within the documented price interval. A competitor's $75 offer does not require the retailer to reduce its own floor to $75.

If the internal target were $25 instead, the required price would be exactly $100. A maximum allowed floor of $95 cannot protect that target. Do not opt that product into this discount program under these assumptions or lower the floor just to make a feed value valid; keep accurate costs and choose an appropriate business decision. This example does not represent the fees of Google or any specific payment processor.

## Keep the comparison defensible

- Compare the same sellable SKU, packaging, condition, currency, destination, observation date, and terms. An ad-click-specific optimized price and the public ordinary price may differ: Google's [automated discounts overview](https://support.google.com/merchants/answer/15010391?hl=en) describes discounted prices shown to shoppers arriving from eligible Shopping ads. Label the observed acquisition path; do not replace every price record with one discounted quote.
- Maintain separate columns for public product price, merchant COGS, internal costs/target, applicable minimum price and shopper shipping. Follow the region-specific tax convention and keep separately charged shipping out of the submitted minimum price, even when your internal profitability calculation accounts for actual fulfillment costs.
- Confirm missing cost inputs instead of treating them as zero. The floor is only as good as the model; if returns or fulfillment costs vary with the product and channel, update the calculation using your own observed data.
- Do not use a vendor-reported gross profit estimate as evidence of net business profit. Confirm actual delivered volume, discounts and all applicable fees before assessing the economics.

Public offer snapshots from the [TubeText idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper) can be a benchmark for comparable product offers. They do not reveal a competitor's cost of goods, private merchant settings or realized profit. Join the merchant's authorized cost and checkout data separately.

These calculations are hypothetical and do not change a Merchant Center feed, configure discounts, run an Actor, or test any live checkout.
