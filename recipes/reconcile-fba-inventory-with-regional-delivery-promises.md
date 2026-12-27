# Reconcile FBA inventory with regional delivery promises

A product can have units in Amazon's network while buyers in different places see different delivery dates. Before explaining a regional ranking change as an inventory shortage, check three separate records: the seller's inventory status, the shopper's delivery promise, and the observed search position.

This is a static reconciliation worksheet for sellers reviewing their own authorized records. The example below is fictional, not live Amazon inventory or a verified causal ranking model.

## Keep the evidence separate

| Evidence | What to retain | What it cannot establish alone |
|---|---|---|
| Seller's authorized inbound records | SKU, ASIN, shipment ID, received date and quantity | That received units are ready for sale |
| Authorized FBA inventory summary | Marketplace, condition, fulfillable, inbound, reserved and unfulfillable quantities, timestamp | Distribution or availability at any individual ZIP code |
| Authorized fulfillment-center records, if available | Center, SKU, quantity, processing/transfer status and timestamp | The delivery promise for a particular customer |
| Shopper-facing offer observation | ASIN, offer/seller, condition, ZIP or delivery area, time, membership context and displayed delivery date | Local warehouse quantity, which center will ship, actual arrival or a sale |
| Search-result observation | Same search term, context and time, position and sponsored indicator | Organic rank if sponsored or unknown; cause of any ranking change |

Amazon's [FBA Inventory API overview](https://developer-docs.amazon/sp-api/docs/fba-inventory-api) describes marketplace-level inventory and separate quantity categories. Access is for sellers with the appropriate authorization. Marketplace totals are not a postal-code inventory feed.

## Example: what to investigate first

Assume one seller owns ASIN EXAMPLE-A (fictional), has 500 received units and observes 310 fulfillable units in the US marketplace. The counts are different measures from an illustrative authorized record, not a conservation equation. Suppose the archived records show:

| Region / order context | Earlier displayed promise / organic position | Later displayed promise / organic position | Assessment |
|---|---|---|---|
| ZIP A, same offer and membership | 2 days / 8 | 5 days / 19 | Concurrent slower promise and worse position; investigate |
| ZIP B, same offer and membership | 2 days / 9 | 2 days / 9 | No change in this comparison |
| ZIP C, membership changed | 2 days / 8 | 5 days / 15 | Not comparable until matching context is obtained |
| ZIP D, same offer but later result sponsored | 2 days / 10 | 4 days / sponsored 3 | Delivery observation only; no organic position comparison |
| ZIP E, later promise unavailable | 2 days / 7 | unknown / 16 | Missing promise; do not classify delivery change |
| ZIP F, different marketplace or offer | 2 days / 12 | 5 days / 25 | Different offer/context; exclude from paired comparison |

ZIP A's observed delivery change is +3 days, and its position changes by +11 (larger position numbers mean lower placement). The example does not identify a distribution decision, an Amazon policy change, a stock count in ZIP A, or a causal effect on ranking. ZIP B is a useful comparison, not a controlled experiment. A missing result is not a zero rank, and a sponsored position is not an organic position.

## A practical reconciliation checklist

1. Match marketplace, ASIN/SKU, offer/condition, keyword and membership context before comparing observations. Record both times and the actual delivery area. Only use records you are authorized to access; don't retain a shopper's street address.
2. Compare the seller's received, processing, reserved and fulfillable evidence over the same observation window. Do not infer inventory status from a delivery badge. Keep transfer evidence separate from receiving.
3. Flag areas where both delivery and organic position changed. Mark unknown or unmatched values explicitly, rather than treating absent data as zero.
4. Examine the seller's own authorized fulfillment and transfer records for the flagged SKU and time range. If center-level data is unavailable, mark the regional allocation unknown. Do not attempt to infer an exact warehouse from shopper promises.
5. Check other explanations, including offer changes, promotions, sponsored placement, category or query changes, and seasonality. Escalate based on the seller's actual shipment and inventory evidence, not just a search snapshot.

## What TubeText can help with

[TubeText Amazon Product API & Scraper](https://apify.com/tubetext/amazon-product-search-scraper) can support the public listing comparison portion with product identity, price, search position and optional detail fields. The [input schema](https://apify.com/tubetext/amazon-product-search-scraper/input-schema) offers country/marketplace selection, not a delivery-ZIP input. The [output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) describes search-result position, sponsored indicator, displayed delivery text and optional availability details. Those fields are not promised delivery to arbitrary ZIP codes or verified local inventory. Keep any separately obtained, authorized regional shopper records as a distinct dataset.

A missing delivery field should stay unknown. Search-result rank is not automatically organic rank. Seller Central/SP-API inventory, fulfillment-center allocations, order fulfillment and actual delivery require separate authorized evidence. The worksheet involves no Actor execution, paid data retrieval or result guarantee. Check the Actor's current pricing and terms before using it.

Last checked: 2026-12-27. Static educational example by TubeText Labs.
