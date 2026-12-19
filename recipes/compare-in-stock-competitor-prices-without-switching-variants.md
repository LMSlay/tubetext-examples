# Compare in-stock competitor prices without switching variants

A lower displayed price is not necessarily a cheaper available offer. Compare an exact variant and pack size, from an identified seller, under the same market, delivery context, currency and offer conditions. Record when each was observed. Never treat an unknown stock flag as confirmed availability.

| Synthetic observation | Comparison result |
| --- | --- |
| The same red 500 ml bottle drops from $18 to $16. Both observations show in stock, same seller and location. | Match the offer and report the observed $2 change. |
| The $16 listing now shows out of stock; another matching seller still offers $18 in stock. | Lowest confirmed available price is $18. Label the change as availability, not a $2 price increase by the original seller. |
| The page changes its default from 500 ml to 250 ml and shows $12. | Do not report a price drop for the 500 ml variant. |
| The $15 price needs a member login, or the destination store is unknown. | Retain the row with its condition or uncertainty; do not merge it into the public like-for-like minimum. |
| Your product is out of stock even though comparable competitor offers exist. | Record the competitor observations, but do not treat them as an actionable own-price alert by default. |

Useful export fields: stable product and variant identifiers where visible, seller, pack quantity, location or market, currency, price type, displayed price, availability and observed timestamp. If a field is missing, preserve that limitation rather than fill it using another shop or variant.

In [CT Shop's interview with Prisync](https://prisync.com/portfolio/how-ctshop-used-prisync-to-increase-sales-through-price-monitoring/), the retailer describes daily exchanges with its internal systems and responding on its own in-stock products. That case does not establish the same results for another store. For a public TikTok Shop observation starting point, see [TubeText's Sales & Stock Tracker example](https://apify.com/tubetext/tiktok-shop-product-scraper/examples/tiktok-shop-sales-stock-tracker). This guide describes an external comparison checklist, not a claim that the Actor verifies delivery ZIPs, member checkout prices, or applies price changes. All five examples are synthetic.
