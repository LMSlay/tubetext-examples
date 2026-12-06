# Keep a Shopify product when its price is not shown

A product ID, title and valid catalog link can identify a product even if a public card doesn't show the price or a buy button. Keep the identity decision separate from a price or checkout decision.

[Shopify's B2B account guidance](https://help.shopify.com/en/manual/b2b/companies-and-customers/company-account-requests) says stores can hide prices, purchase buttons or products from visitors who aren't logged in. That is one possible reason for a missing field; don't label every missing price “B2B” without evidence.

## Fictional catalog migration

| Card | Evidence you have | What to keep |
| --- | --- | --- |
| A | Product link maps to an exact item in the supplied catalog; no price or buy button visible | Product ID and link, price unknown, availability unknown |
| B | Same evidence as A, plus a public price of $24 for the exact variant | Product ID, variant and observed $24; no checkout confirmation |
| C | A lifestyle photo similar to A but no linked item or catalog match | Image-only evidence; don't assign it to A |

The migration has **two matched product cards, one priced**. A would disappear if your card detector required a currency symbol, but turning its missing price into $0 would be worse: it would win a price comparison by mistake.

Keep the original link, exact variant if known, source time, market and viewer context next to the data. Only enrich the unknown fields from an authorized source for that item and context. Don't infer stock from a missing buy button or fill a public price from a different buyer catalog. For a sale where the displayed promo and selected variant differ, see [the variant-link check](shopify-sale-card-variant-deep-link.md). This example is static; no catalog, shop settings or checkout was changed.
