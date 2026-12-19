# Check TikTok Shop visibility and buyability separately

A shop can list a product as live while a shopper cannot find it. A storefront can show a USD price while a specific pack is out of stock or cannot be delivered to the intended destination. Those are different findings.

1. **Record where you saw the product.** Keep the exact listing URL, observed storefront, currency, surface (search, storefront, or direct link), and observation time. A direct link working does not prove that a keyword search returns it. A row returned without an exact storefront match is not verified US discovery.
2. **Name the variant in the price and stock columns.** A one-pack and a six-pack may share the listing but have their own SKU, price and availability. [TikTok Shop's US seller guide](https://seller-us.tiktok.com/university/essay?knowledge_id=603906625865518) covers variant prices and stock. Keep listing-level sales in a separate column; don't attribute them to a specific pack unless the source has that breakdown.
3. **Check the destination separately.** Availability and delivery can differ by variant and destination. If you didn't check the variant on the shopper-facing surface for the target destination, record `destination_unchecked`. Don't treat a USD listing, an active seller status, or an enabled button as purchase confirmation.
4. **Distinguish a valid negative from no observation.** A visible “not available in your region” message is a scoped negative; a blank export, timeout, or access restriction is unknown. Preserve the observed reason and time. Don't turn unknown stock into zero stock or exclude a competitor on that basis.

The existing [TubeText TikTok Shop Product Scraper](https://apify.com/tubetext/tiktok-shop-product-scraper) documents product, store and category URL input. Use its output as research evidence, not checkout verification. This guide does not announce keyword discovery or a new Actor capability.

| Synthetic observation | Record |
| --- | --- |
| Seller status Live; listing absent from the intended search check | Live status and search absence separately |
| US direct product page opens, keyword search not checked | Direct visibility; search unknown |
| $8 starter pack and $30 six-pack share one listing | Distinct variant prices, no pack-level sales inference |
| Variant listed in stock but delivery destination not tested | In-stock observation; destination unknown |
| Timeout returns no usable row | Fetch unknown, not out-of-stock |

These are static examples, not live orders, Actor runs, or delivery checks.
