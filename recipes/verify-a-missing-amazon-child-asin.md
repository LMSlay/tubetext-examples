# Verify a missing Amazon child ASIN

Use this when a size, color or pack disappears from Amazon search, or a product link opens a different variation. “I couldn't find it” is useful evidence. It is not a stock count.

1. **Pin the known child and the marketplace.** Save the exact ASIN, expected variation, market, destination context and observation time. Search-result titles and a parent's representative image are not a variation map.
2. **Compare search with the exact detail page.** Record whether the child appeared in the search sample. Open the known child URL and record the variation actually selected. If the URL shows a different pack or size, don't attach that offer or price to the original child.
3. **Separate relationships, offers and seller stock.** A child may be in the variation family but not shown on one surface. A visible detail page may have no offer that you can verify for that destination. If you manage the listing, use your authorized seller data to inspect the parent relationship, listing issues and live fulfillment availability separately. Do not use that workflow to infer a competitor's inventory.
4. **Keep the unknowns in your report.** Mark a search miss as “not surfaced in this search”; mark an unavailable offer as “no offer observed for this selection”; mark a mismatched variation as “selection unverified.” A later check can change one without changing the others.

| Synthetic check | Report |
| --- | --- |
| Search shows a blue XL; exact red XL detail page displays a verified offer | Red XL searchable status not confirmed; red XL offer observed |
| The three-pack URL opens on a one-pack selection | One-pack offer only; three-pack status not verified |
| A child appears in the seller's relationship view but there's no visible detail offer | Relationship verified for owned listing; public offer not observed |
| A row reports three variations | Count is three in that result; child IDs and stock not established |

[Amazon's variation FAQ](https://sellercentral.amazon.com/help/hub/reference/external/G7UJDST28Q5Y7PWY?itemid=1791&locale=en-us) explains category-dependent display. [Amazon's listing issue reference](https://github.com/amzn/selling-partner-agentic-toolkit/blob/main/skills/listing-issues/references/issue-taxonomy.md) distinguishes buyability and search discoverability. The [Catalog Items reference](https://developer-docs.amazon/sp-api/lang-en_us/docs/catalog-items-api-v2022-04-01-reference) and [Listings Items API](https://developer-docs.amazon/sp-api/docs/listings-items-api) document relationship and seller availability interfaces for authorized use.

[TubeText Amazon Product Search](https://apify.com/tubetext/amazon-product-search-scraper/input-schema) documents product inputs by known ASIN or URL. Its [output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) describes an optional availability text field and variation count. This example does not establish complete enumeration, exact child selection at runtime, or actual inventory. No live run was used.
