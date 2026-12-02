# Track TikTok Shop sold counters without calling the change net sales

The public sold counter is useful for comparing snapshots of the same US listing. It is not an order ledger. [TikTok Shop's seller analytics](https://seller-us.tiktok.com/university/essay?default_language=en&identity=1&knowledge_id=2891075188115246) reports sold quantities and refunds separately; its [post-purchase dashboard](https://seller-us.tiktok.com/university/essay?default_language=en&identity=1&knowledge_id=5418673095706410) exposes cancellations and returns for the seller's own shop. Those records aren't available from a competitor's public counter.

| Fictional observation | What it supports |
| --- | --- |
| Listing P1 shows 1,240 sold Monday and 1,275 Tuesday | The observed counter rose by 35. Net units, order count and revenue are unknown. |
| The same listing shows 1,272 Wednesday | A decrease of 3 is an observed correction or anomaly to investigate, not proof of 3 returns. |
| A lookalike listing P2 shows 98 sold Thursday | A different product ID. Do not continue the P1 series with it. |

Keep the product ID, market, fetch time and source surface. Don't mix a shop-wide total, a product-level count and a variant's inventory. If a snapshot fails or a listing changes, log the gap; don't insert zero. For your own store, reconcile seller records using the same date basis, distinguish units from orders, and note whether later refunds have arrived. Do not subtract refund events from a public counter with unknown rules.

The [TubeText TikTok Shop Product Actor](https://apify.com/tubetext/tiktok-shop-product-scraper) documents `productId`, `soldCount` and SKU stock snapshots for US listings. Use them as public signals, not verified net sales or a product's margin. Review [pricing](https://apify.com/tubetext/tiktok-shop-product-scraper/pricing) before running. TubeText Labs maintains the Actor. Figures are fictional; no Actor or seller-account access.
