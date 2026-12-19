# Verify variant IDs before a catalog bulk import

A bulk update can leave the same SKU and customer-facing URL visible while recreating a variant. If a warehouse mapping or a saved comparison keys on the old variant ID, a surface-level check misses the break.

Before a price-only update, save a shop-scoped snapshot with exact native product and variant IDs, option values, price, and variant image associations. Keep IDs as strings. Select a small test batch in a development store before touching the catalog. Record exactly which fields are meant to change.

| Synthetic before and after | Decision |
| --- | --- |
| Variant `gid://shopify/ProductVariant/41` changes from 10.00 to 11.00; options and image links stay put. | Accept the expected price change. |
| SKU and URL stay the same, but variant 41 disappears and variant 71 appears. | Flag an identity replacement. Do not attach old history or inventory references to 71 automatically. |
| A sibling variant is absent after the import; the changed variant still looks fine. | Stop the rollout. Check variant counts and native IDs for the whole product, not only the edited row. |
| Variant 41 keeps its price and ID, but its image association disappears. | Flag an unexpected edit even when the product still has a primary image. |
| The public snapshot has an unchanged item and price, but no native variant ID. | Mark the public comparison as matched on visible fields only. Verify identity in the merchant's own export or admin data. |

[Shopify's import guidance](https://help.shopify.com/en/manual/products/import-export/import-products) explains that changing option values can create new variant IDs. Its [CSV rules](https://help.shopify.com/en/manual/products/import-export/using-csv) distinguish a blank included field from an omitted non-required column, with dependencies between some fields. A backup is evidence of the prior state, not a guarantee that reimporting preserves those IDs.

A public catalog export can serve as a second check of visible prices and options where supported. For example, see [TubeText TikTok Shop product data tools](https://apify.com/tubetext/tiktok-shop-product-scraper/examples/tiktok-shop-sales-stock-tracker) for marketplace observations. Those observations do not supply Shopify admin IDs or modify a store. The examples above are synthetic; no live import or Actor run was performed.
