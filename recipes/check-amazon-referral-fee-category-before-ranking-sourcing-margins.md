# Verify the Amazon referral-fee category before ranking sourcing margins

A visible product category, search path or Best Sellers Rank describes discovery. It does not establish the selling fee classification. A supplier spreadsheet joined to an ASIN may still produce the wrong margin if it uses the public browse category as the referral-fee category.

## Two different kinds of evidence

The current [US Amazon selling price schedule](https://sell.amazon.com/pricing) explicitly distinguishes public store categories from fee categories. Its camera-plus-accessory bundle footnote places that bundle in Electronics Accessories. Check actual product composition and Amazon's applicable fee-category guidance, rather than assigning a category merely because it has a lower fee.

The schedule calculates the referral fee on the applicable customer price, including delivery and gift wrap, with the category minimum where specified. Some categories use price brackets across the entire amount; others use marginal portions. They are not interchangeable.

For an authorized selling partner, the [Product Fees API ASIN estimate](https://developer-docs.amazon.com/sp-api/reference/getmyfeesestimateforasin) produces an estimate for the proposed price and marketplace with a request identifier. Amazon warns that actual charges can differ, including when catalog dimensions do not match the real inventory. This is a separate account-specific estimate, not a public product-page fee field.

## Synthetic calculation, US dollars

Use the US schedule observed December 31, 2026. Check the applicable fee schedule again at your actual selling date.

Suppose a $120 camera/accessory bundle has $10 delivery charged to the buyer, so total sales price is $130. Assume the documented bundle classification applies.

| Model | Calculation | Referral fee |
|---|---|---:|
| Consumer Electronics mistakenly used | 8% × $130 | $10.40 |
| Electronics Accessories | 15% × $100 + 8% × $30 | $17.40 |
| Underestimate | Difference | $7.00 |

Current published minimum for these categories is $0.30. At $1, the calculated percentage is less than the minimum. A separate illustration of the Clothing and Accessories thresholds: a $20 sale at 10% has $2 fee; $21 at 17% has $3.57 fee. That is a whole-price bracket, not applying the higher rate solely to the dollar above $20.

If all other assumed unit costs (product, delivery, fulfillment, and other known expenses) sum to $107 on the $130 sale, estimated contribution becomes $5.60 with the correct fee, rather than $12.60. Another product offering $8 contribution would outrank this example only after the fee classification is corrected. These are fictional inputs, not a margin claim about an actual item; taxes, returns, storage, ads and any unmodeled costs must also be accounted for.

## Keep the join explicit

- Record the exact variant/pack, marketplace, observed price and observation time, product identity, seller SKU mapping and the private fee classification or documented estimate where authorized.
- Calculate with the sale price, shipping charged to the customer and gift-wrap amount for that transaction. Keep promotions/refunds and separate posted charges apart from estimated recurring fees.
- If the classification or quantity is unresolved, keep a range of clearly labeled scenarios or mark the item unrankable. Do not change categories, list a product or assert eligibility based on a price scraper.
- When fees actually post, reconcile the order and fee amounts to the schedule in effect for that transaction. Keep the estimate and invoice separate.

[TubeText Amazon Product Search](https://apify.com/tubetext/amazon-product-search-scraper) can enrich a verified ASIN shortlist with public price and product data. The [published output fields](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) include public categories and optional Best Sellers Rank, not the seller's authoritative fee classification, private fee estimate or settlement. Use your authorized Amazon account and actual transaction evidence for those fields.

This is a static example; no real product purchase, Seller Central fee estimate, account access or Actor run was performed.
