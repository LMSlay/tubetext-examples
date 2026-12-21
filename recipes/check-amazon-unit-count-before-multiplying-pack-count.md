# Check an Amazon multipack's unit count before multiplying

An offer can have a per-box price and a per-piece price. Compare offers using the same denominator, for the exact selected variant, or keep them out of the ranking.

[Amazon's US total product quantity variation documentation](https://sellercentral.amazon.com/help/hub/reference/external/GX7Q9UTY54QCWP92) describes a phased variation option where Unit count is already the total across packs. That is not a promise that every category, marketplace or listing exposes this field. [Amazon's price-per-unit guidance](https://sellercentral.amazon.com/gp/help/external/G201618190?locale=en-us) uses different units depending on the product. Grocery [Item Package Quantity](https://sellercentral.amazon.com/help/hub/reference/external/G201824430) may describe sellable packages rather than the number of pieces inside.

### Static example: $18 for three boxes of 72 zip ties

| Verified denominator | Result |
| --- | ---: |
| 3 boxes | $6.00 per box |
| 216 total ties | about $0.083 per tie |
| 216 multiplied by 3 again | Invalid; counts each box twice |

1. Record the selected child ASIN, marketplace, price and timestamp. Check that quantity and price came from that same offer or variant, not different search rows.
2. Keep the exact displayed quantity label, the number and its unit. If the listing gives a verified per-box count, multiply by the number of boxes once. If it states the total, use that total directly.
3. Compare like with like. A price per foot is not a price per cable. If the listing doesn't establish the unit, or its title and variant details disagree, mark the comparison unresolved. Retain the source-displayed unit price and the independently calculated figure separately when both are available.
4. Keep taxes, shipping and conditional promotions outside this toy math. If ranking by delivered cost, calculate consistently for all offers and capture the conditions.

[TubeText Amazon Product Search](https://apify.com/tubetext/amazon-product-search-scraper) documents offer discovery from search. Verify quantity on the selected listing before ranking. This synthetic example does not run the Actor or claim it exports the seller-side pack fields or certified unit prices.
