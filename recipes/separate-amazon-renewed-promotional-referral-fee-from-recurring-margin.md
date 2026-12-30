# Separate the Amazon Renewed promotional referral fee from recurring margin

A public Renewed product price may look attractive for resale, but a temporary reduced referral rate is not a permanent unit-cost assumption.

## Verify the selling fee category and time window

Amazon's US [Renewed program overview](https://sellercentral.amazon.com/gp/help/external/G201648580?locale=en-US) lists a promotion from October 19, 2026 through October 18, 2027. The program overview and [2027 US fee-change announcement](https://sellercentral.amazon.com/help/hub/reference/external/G201411300?itemid=23011&locale=en-us) describe an automatic 10% referral rate for qualifying Renewed ASINs in eligible categories. For example, the overview lists Home and Kitchen at 15% normally, and Base Equipment Power Tools at 12% normally. The reduction is not an exemption from other selling fees, nor is it an automatic approval to sell Renewed products. Verify the effective fee in your seller account before committing to inventory; documentation versions and actual transaction eligibility can differ.

The [Renewed listing guide](https://sellercentral.amazon.com/help/hub/reference/external/GZZVY5QX4DZHWHSW?locale=en) separately describes pricing relative to the matching new product and the next higher Renewed condition. Confirm those requirements and the exact condition. A used offer, a similarly named listing, a keyword category or a new-equivalent ASIN is not proof of promotional eligibility.

## Synthetic comparison: referral fee only is not net profit

Suppose two US qualifying Renewed candidates each sell for $100, excluding tax, with no separate shipping or gift-wrap charge. Other per-sale costs below are invented, including acquisition, refurbishing, fulfillment and a provision for returns and guarantee claims. Real costs vary.

| Input per unit | A: Home and Kitchen | B: Base Equipment Power Tools |
|---|---:|---:|
| Sale price | $100 | $100 |
| Other costs | $78 | $80 |
| Promotional referral (10%) | $10 | $10 |
| Contribution during promotion | $12 | $10 |
| Normal referral | $15 | $12 |
| Contribution after promotion | $7 | $8 |

A ranks first during the promotion, B ranks first at normal rates. The promotion saves A $5 and B $2 per eligible sale. If A sells 60 units while eligible and 40 after the window, modeled contribution is 60 × $12 + 40 × $7 = $1,000 rather than $1,200. A dated sell-through scenario matters; do not apply the promotional rate to all inventory just because it was purchased before the deadline. Treat actual transaction fee and promotion-eligibility dates as separate evidence. Contribution here is not business net profit; fixed overhead, ad cost, taxes and additional risks may differ.

If the comparable new product price falls from $120 to $100, a 5% minimum discount against that new price moves the corresponding ceiling from $114 to $95, subject to condition-specific rules and actual eligibility. At $95, holding other costs constant for A, its modeled promotion contribution is $95 − $9.50 − $78 = $7.50; normal-rate contribution is $95 − $14.25 − $78 = $2.75. Do not assume that price is compliant or competitive without verifying the matched offers and all applicable rules.

## Keep the public-price observation separate

The [TubeText Amazon Product Scraper](https://apify.com/tubetext/amazon-product-search-scraper) can collect public ASIN and price observations from product links, ASINs or keyword searches. See the [input schema](https://apify.com/tubetext/amazon-product-search-scraper/input-schema) and [output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema). The documented fields include `asin`, `price`, `currency`, `country`, and optional details such as `soldBy`, `shipsFrom` and `categories`; conditions and private program eligibility must be verified independently rather than inferred from these columns.

Record observation time, marketplace, exact model/variant, matched new and Renewed ASINs, actual condition and seller, separate fee category and seller approval, expected sale dates, dated applicable rates, other cost assumptions, and actual fee transactions when available. Unknown inputs should block a definitive profitability rank. The Actor does not access your private seller approval, cost ledger, guarantee claims, or fees paid.

This worksheet is a static illustrative calculation. No live Actor run, fee estimate request, marketplace listing, sale or purchase was performed. Refer to the current Store pricing for Actor Start, product and optional detail charges.
