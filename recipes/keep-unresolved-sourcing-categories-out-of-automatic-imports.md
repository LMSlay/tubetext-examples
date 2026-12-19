# Keep unresolved sourcing categories out of automatic catalog imports

[Shopify product taxonomy issue #1063](https://github.com/Shopify/product-taxonomy/issues/1063) describes a seller unable to find a suitable category for some caravan and camper-trailer parts. The report documents a classification problem, not proof of a channel exclusion or an app-wide bug.

For each sourced product, store the original category text and path unchanged. Separately store the destination taxonomy version, candidate category ID, evidence, and decision state. A taxonomy match is an attribute of the mapping, not a reason to rewrite the observed source. Check the [destination taxonomy object](https://shopify.dev/docs/api/admin-graphql/latest/objects/TaxonomyCategory) for the identity and hierarchy; a leaf flag alone does not confirm the correct category or channel eligibility.

| Synthetic input | Decision |
| --- | --- |
| Source item exactly matches an existing destination category | Eligible for reviewed mapping; keep the source path |
| An awning fitting only has an apparently similar plumbing category | Hold as unresolved; do not fill the candidate as confirmed |
| An exact category exists in the old taxonomy list but is missing in the current one | Keep the old mapping for audit; revalidate before export |
| No usable source category | Keep the row for research; mark category unknown and route to review |

Don't let a blank category silently remove a viable sourcing row. Don't ship a guessed fallback to a storefront or channel feed. Report exact matches, unresolved rows, and unmapped source records separately.

[TubeText's Taobao sourcing export](https://apify.com/tubetext/taobao-tmall-scraper) can support shortlist research. It does not provide Shopify taxonomy classification, channel eligibility, or controlled storefront writes. The four cases are static; no store, Actor, or channel feed was changed.
