# Separate a Google Shopping monthly installment from the pay-in-full price

A “$25/month” badge is not a $25 device. Keep the pay-in-full price separate from the installment terms and compare the same variant, currency, market, and acquisition type.

[Google Merchant Center’s installment specification](https://support.google.com/merchants/answer/6324474?hl=en) describes the monthly amount, number of months, and optional disclosed down payment. It also describes extra fields and different rules by country and product type. The display may not expose every term you need to compare offers.

| Synthetic observation | Comparable reading |
| --- | --- |
| $25 monthly × 24, $100 down, no other charges shown | $700 in known scheduled payments; additional fees or a final payment can change the actual total |
| $600 payable in full for the same device | $600 cash price; shipping and tax still need checking on both offers |
| $20/month, duration or down payment not confirmed | Unknown contract total; don't use $20 in a lowest-cost sort |
| A lease that ends with returning the item | Different deal from buying it; compare ownership and any buyout separately |

Use explicit zero only when the offer confirms no down payment; do not set a missing field to zero just to rank a public card. If a lender or seller publishes a total amount owed, verify it against the itemized terms rather than adding it again. Check fees, required service plans, credit or trade-in conditions, and whether tax/shipping are included before making a decision.

These are fictional numbers, not offers or financial advice. [TubeText idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper) is a separate public merchant-offer discovery tool. A public snapshot is not a full finance contract or a verified checkout quote. See also [comparing observed totals with shipping](idealo-compare-price-including-shipping.md). No paid run or purchase was made.
