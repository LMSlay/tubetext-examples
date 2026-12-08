# Match a Google local stock result to both the product and the store

A product can be in stock online and sold out at the store the shopper picked. A different branch can have it. Keep the product and store together when checking local inventory.

[Google Merchant Center’s missing inventory guide](https://support.google.com/merchants/answer/14980864) calls for an exact product ID match between the product and local inventory data, and tells merchants to verify the store code and availability. The product record is not a substitute for the local row.

| Fictional observation | What a comparison should say |
| --- | --- |
| SKU `M-BLUE`, North branch: out of stock; South branch: in stock | North is out of stock, even though South has it |
| SKU `M-BLUE`, East branch: no matching row | East stock unknown, not confirmed sold out |
| SKU `M-BLUE` online: in stock; no local record | Online availability is not local availability |
| North has `L-BLUE` in stock, but the shopper asked for `M-BLUE` | Wrong size; do not use the other variant’s stock |

Within a single merchant/feed namespace, join using exact product ID and store code. Compare records for the same effective window; for different merchants, do not assume their store codes or IDs are globally unique. Keep `unknown`, `out of stock`, and `in stock` distinct. For an actual pickup decision, verify stock and service hours with the seller; a feed observation is not a reservation.

This is a static example, not an inventory feed audit. Public offer snapshots such as [TubeText idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper) are for discovering seller offers, not a source of merchant store codes or confirmed branch inventory. For prices, see [separating pickup and delivery offers](google-shopping-delivery-vs-store-pickup-price.md).
