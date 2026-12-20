# Compare new, open-box and refurbished prices without mixing conditions

The same model or EAN can identify three offers with different conditions. If an open-box unit becomes cheapest, that doesn't make the new unit cheaper. Keep one low-price series per condition rather than overwriting yesterday's new price.

| Fictional offer for the same model | Item + shipping | How to record it |
| --- | --- | --- |
| New from shop A | €119 + €0 = €119 | New baseline |
| Open-box return from shop B | €94 + €6 = €100 | Open-box, with seller's condition text |
| Refurbished from shop C | €89 + €5 = €94 | Refurbished, with seller's grade and warranty if stated |
| No condition or shipping on the offer row | €85 + unknown | Unverified: exclude from condition-specific totals |

A buyer willing to accept refurbishment sees a €25 difference between the illustrated offers. A buyer who wants new sees no evidence of a price drop. Check that the seller, exact variant and stated condition match before treating an offer as comparable. Keep accessory completeness, the seller warranty and return terms alongside the offer; don't infer them from the product page or use them to redefine the condition.

The [idealo merchant feed specification](https://idealo.github.io/partner-web-service/docs/v2/) separates condition type from condition grade, and [its merchant CSV guidance](https://idealo.github.io/csv-importer/en/csv/) distinguishes refurbished from B-Ware. Use the data you are authorized to export, and keep the supplied label when classification is uncertain. The [TubeText price export](https://apify.com/tubetext/idealo-price-scraper/input-schema) documents price and shipping fields; do not infer condition or completeness when it is absent from your export. This is a static example, not a live price comparison or a service run.
