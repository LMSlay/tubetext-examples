# Verify imported product variants before publishing AI-written catalog copy

A supplier importer can retain variant details that the catalog tool never returns. In one [reported import of about 200 draft listings](https://github.com/timayz/timada/issues/926), the [tool exposed some variant IDs and prices but omitted options and other details](https://github.com/timayz/timada/issues/928). That left the writing step guessing from titles. The report does not establish that every affected supplier record contained every field.

## Diagnose one draft before reimporting anything

1. Pick one listing with at least two options and a visible difference in price or image. Keep it as a draft. Save the supplier link, product ID, and the selected variant's supplier ID, if available.
2. Compare three views: the supplier's selected option, the importer's saved variant record, and the actual payload given to the copywriter. If the saved record has a value but the payload omits it, fix the field mapping or supply reviewed data. Reimporting the same item will not fix a missing projection. If the importer itself lacks a value that the supplier shows, investigate the import. If the supplier does not confirm it, omit the claim.
3. Match records by a verified supplier product and variant ID, or a reviewed crosswalk. Do not join by row order, title similarity, or a bare option such as `Black`. Check price, currency, ship-to country, and eligibility for the same selected option before using a price.
4. Record unresolved fields per variant. An unverified value must not overwrite a reviewed one. Keep drafts with unresolved required fields out of the publish batch; omit optional claims you cannot verify.

| Synthetic check | What should happen |
| --- | --- |
| Saved variant says `47 / Black`; copywriter payload has only the variant ID | Flag missing mapping, not missing supplier data. |
| Lowest displayed price is $12 for size 38; selected size 47 is $15 | Do not write $12 as the size-47 price. |
| Listing main image shows blue; the selected SKU is black | Do not label the main image as a black-variant photo. |
| $9 offer is flagged for new shoppers | Do not use it as ongoing unit cost. |
| Both variants say `Black`, but their IDs and pack sizes differ | Treat them as separate; hold if the crosswalk is missing. |
| Material appears only as an ambiguous word in a generated title | Omit the material claim until verified against a source. |

## Where a search export fits

[TubeText's AliExpress Search Scraper output schema](https://apify.com/tubetext/aliexpress-search-scraper/output-schema) documents a lowest-variant price, a listing main image, and a new-shopper deal flag. Use those search results to shortlist listings, not to certify an individual variant's options, image, price, inventory, or supplier cost. The table above uses invented test data; it is not a live import or a fix for the linked issue.
