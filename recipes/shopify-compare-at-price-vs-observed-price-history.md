# Separate Shopify's compare-at price from observed price history

A crossed-out number next to a price is not a timestamped observation. If you're auditing a catalog, keep the current offer, displayed reference, and historical evidence in different fields.

## Compare the same variant in the same market

[Shopify's sale-price guide](https://help.shopify.com/en/manual/products/details/product-pricing/sale-pricing) describes Compare-at price as the original-price field for displaying a sale. The field stores a value, not a record of when the seller offered that price. Shopify also documents that [Catalog list price](https://help.shopify.com/en/manual/shopify-catalog/mapping#choose-the-list-price-for-ai-agents) can be sourced from Price or Compare-at price, and that an AI channel's display may differ from the store. That means a Catalog reference and a direct-store price can both be valid observations of different fields.

**Fictional example, one edition of a book in one market:**

| Source | What you saw | What the record supports |
| --- | --- | --- |
| Seller page today | $24 today; $32 crossed out | Current advertised offer and displayed reference |
| Same seller and edition, captured June 1 | $28 offered | Advertised price observed on June 1 |
| Publisher price sheet | $32 suggested retail price | Publisher recommendation, not seller history |

The two seller snapshots show $28 → $24 at those capture times, not $32 → $24. Even the $28 snapshot does not prove a completed sale or show how long the price lasted. If the edition, seller, currency or market doesn't match, keep the earlier row out of the comparison.

## Keep reference and history independently auditable

Record exact variant ID, edition or GTIN, seller, market, currency, source URL, capture time, current item price and any shipping separately. Store the reference amount and its label separately; keep the label unknown when you cannot verify it. Don't invent an earlier observation to fill a missing field. If you're checking a Shopify Catalog preview, verify the same variant on the actual channel too; the preview isn't its final rendering.

[TubeText's idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper) can collect public offer snapshots on supported markets, including per-seller prices and shipping when available. It does not turn a reference price into past transactions or read a merchant's private catalog. This worked example is static; no Actor or store was operated.
