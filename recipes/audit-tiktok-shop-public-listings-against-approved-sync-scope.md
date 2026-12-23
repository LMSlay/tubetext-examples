# Audit public TikTok Shop listings against your approved sync scope

A merchant who syncs a Shopify catalog to TikTok Shop needs to know whether the *public storefront* matches the intended publication decision. Product discovery and sales research exports alone cannot tell whether the connector correctly published, suppressed or mapped a product.

[TikTok's Shopify Shop Management guide](https://seller-us.tiktok.com/university/essay?course_type=1&from=search%7BcontentIdParams%7D&identity=1&knowledge_id=3945538525972266&role=1) documents seller-side product status, category mapping and separate controls for information, inventory and price. Use merchant-authorized records for that part of the audit. The guide also describes short delays for manual inventory changes and price review; do not treat every immediately observed difference as a permanent error.

[TubeText's TikTok Shop Product Scraper output schema](https://apify.com/tubetext/tiktok-shop-product-scraper/output-schema) documents US public product identifiers, title, category path, seller ID, price and optional SKU details. It does not report private publication settings, enforcement reasons, or Shopify-to-TikTok mapping. A public observation is a second source of evidence, not a replacement for the connector.

## Build the comparison from the merchant's approved mapping

Keep these separately:

- Seller-approved publication scope, approved TikTok category/title and expected SKU, including scope version and effective time.
- Merchant-confirmed Shopify product/variant IDs mapped to exact TikTok product and SKU IDs, plus seller and region.
- Public observation with exact product URL, observed identifiers, result status, observation time, title/category and SKU data when available.

Use a known authorized identifier list and compare those public product URLs. Store/category listing samples alone do not establish that every product is present or absent. A different product shown under the same name is not a match.

## Example reconciliation

All identifiers and observations below are invented. No actual storefront or connector was queried.

| Expected mapped item | Approved scope | Public observation | Review outcome |
| --- | --- | --- | --- |
| P1 / SKU-A | Publish; Kitchen | P1 / SKU-A, Kitchen | Observed match |
| P2 / SKU-B | Do not publish | Exact P2 / SKU-B visible | Unexpected public visibility; confirm against current seller status |
| P3 / SKU-C | Publish; Home Office | P3 / SKU-C visible under Garden | Category discrepancy for review |
| P4 / SKU-D | Publish | Product request failed | Unknown visibility, not proof of removal |
| P5 / SKU-E | Publish | Same title but different product ID; mapping missing | Identity unresolved |
| P6 / SKU-F | Publish; new stock 20 | Exact item still shows earlier stock 10, update pending | Wait for documented propagation/review, then recheck within the approved budget |

Report one observed match, two concrete storefront discrepancies, one unavailable observation, one unresolved identity, and one pending update. Do not present this as connector failure prevalence or proof of which component caused a discrepancy.

TikTok also distinguishes [combined listings](https://seller-us.tiktok.com/university/essay?knowledge_id=6102275286288183) from SKU variations: related product IDs can be linked for visual discovery, but still have individual listing histories. Do not merge their IDs simply because the storefront shows them as other choices. A confirmed relationship is a separate field or table.

## Before acting on a difference

1. Verify shop, region, exact product ID and SKU; preserve the source and time of the mapping.
2. Compare the approved TikTok category (not an untranslated Shopify category) and current merchant publication decision.
3. Keep inaccessible, missing, pending and mismatched observations distinct. A failed public lookup cannot prove an item is unpublished.
4. If the same product is discovered from several URLs, deduplicate exact identifiers while preserving the discovery context. Related listings remain separate.
5. Check the current authorized seller-side sync status and any review or enforcement issue before diagnosing the connector.
6. Give the merchant a discrepancy report. Do not automatically publish, remove, remap, or change stock/pricing.

For public US product pages that you may process, the [Actor input schema](https://apify.com/tubetext/tiktok-shop-product-scraper/input-schema) describes product, store and category inputs. Use exact product URLs for this check. Inspect returned status and ensure the necessary fields were delivered; keep an explicit missing value rather than guessing.

This static example does not claim a Shopify integration, private seller access, live transcription/scraping, complete shop coverage, or automated corrections.
