# Avoid double-counting Amazon parent and variant demand

An Amazon search card can show “500+ bought in past month,” then a size or color on the product page can show “100+.” Keep both observations, but don't add them or assign 500 to each variant.

Amazon's [Sales Trend FAQ](https://sellercentral.amazon.com/help/hub/reference/external/G2CRYWPU52D7TGAK) describes the badge as a broad estimate of past-month **customers** across sellers, not exact units or orders. A search presentation with a single child price can reflect that child, while a parent presentation with a price range can aggregate customer counts across children. That aggregation is not a deduplicated count of unique buyers for the entire family.

| Fictional observation | What to keep | What to avoid |
| --- | --- | --- |
| US card shows a family price range and “500+.” | Family-level badge where the surface establishes that scope. | Copying 500 to each size, or summing it with child badges. |
| US product page for Medium shows “100+.” | Child badge for the observed Medium ASIN. | Calling it exactly 100 orders or subtracting it from “500+” to estimate other variants. |
| The Small page has no visible badge. | Badge not observed. | Treating it as zero or as proof sales fell. |
| Medium ranks #18 in one category and #370 in another. | Each rank with its named category and marketplace. | Averaging the ranks, converting them to units, or treating either as keyword position. |

For a repeat report, keep marketplace, ASIN, selected variant, page surface, observation time and visible badge scope. Keep the original badge wording when you can. Use identical categories and marketplaces for BSR comparisons. If you can't verify whether the export observed a parent or a child presentation, label the badge scope unknown rather than guessing from a row ASIN alone.

The [TubeText Amazon Product output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) documents a nullable `boughtPastMonth` field and optional category rank details. An extracted number alone does not supply the display scope or an exact count. Compare it with the visible page if the distinction affects your choice. See [Amazon's BSR guide](https://sell.amazon.com/blog/amazon-best-sellers-rank) for the separate category ranking definition. This is an illustrative example, not a real sales report or Actor run.
