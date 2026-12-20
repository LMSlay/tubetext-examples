# Compare TikTok Shop availability for the selected variant

A product can show “from $9” while the size you want costs $14. It can also look available at the product level even when a specific size is sold out.

## Keep the surfaces separate

| Fictional observation | Record it as | Don't infer |
| --- | --- | --- |
| Search card shows “from $9” | Displayed listing price | The selected size costs $9 |
| Small is $9 and unavailable | Observed state of Small | Every variant is out of stock |
| Medium is $14 and available | Observed state of Medium | The physical warehouse has an exact quantity |
| Large isn't returned in the details | Large not observed | Large has zero stock |
| Affiliate samples aren't available | Sample status on that surface | The same variant is unavailable for retail purchase |

That is one product with two observed retail variants, not two competing listings and not a complete catalog. For a buyer-side comparison, keep market, currency, observation time, product ID and selected variant together. Record the default selection separately if the visible page shows one. Check a like-for-like variant before interpreting price changes. If the product is your own and the public view disagrees with inventory, compare the exact SKU with the authorized seller system before diagnosing a synchronization issue.

## Where TubeText fits

The [TubeText input schema](https://apify.com/tubetext/tiktok-shop-product-scraper/input-schema) distinguishes listing cards from full product details. The [output schema](https://apify.com/tubetext/tiktok-shop-product-scraper/output-schema) defines product-level `price` as the lowest SKU price and can expose an optional `skus` array for individual variants. Keep missing data as unknown. Neither a product-level total nor a lifetime product sales count tells you how many units of one color sold yesterday.

[TikTok Shop listing policy](https://seller-us.tiktok.com/university/essay?knowledge_id=3196690250417921) treats sizes and colors as SKU variants under a product page. Its [seller Product API guidance](https://partner.tiktokshop.com/docv2/page/solution-guidance-product-api) describes a separate seller-authorized inventory workflow. This is a static example; no Actor was run, and the prices and stock above are not live offers.
