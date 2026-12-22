# Check TikTok Shop warehouse mapping before calling a SKU out of stock

A zero on the storefront and physical units in a warehouse can both be true. To figure out what the zero means, check the exact variant, the location mapped to TikTok Shop and which units are available to sell.

[TikTok Shop US inventory guidance](https://seller-us.tiktok.com/university/essay?knowledge_id=4186564050126593) distinguishes total, sellable and locked stock. Its [warehouse guidance](https://seller-us.tiktok.com/university/essay?knowledge_id=6761469874456321) says inventory in a deactivated pickup warehouse is no longer sellable. [Shopify's inventory model](https://shopify.dev/docs/apps/build/inventory-management-apps) also distinguishes on-hand, available and committed units.

### Three synthetic readings for the same variant

| Reading | What you can conclude |
| --- | --- |
| Shopify location A: 12 on hand, 4 committed, 8 available | 8 are available at A according to Shopify, not necessarily on TikTok. |
| TikTok pickup warehouse B: 20 physical units, warehouse inactive | Don't add these to sellable stock on TikTok. |
| TikTok storefront shows zero and mapping for location A is blank | Observe zero on that storefront; mapping and shared-pool status need checking before attributing it to a stockout. |

Match the variant and record the source, timestamp, stock state, location, mapping and whether the location is active. When two channels display the same shared pool, don't add their copies. Only the seller's authorized systems can confirm the mapping and the quantities that can fulfill the order. If a shopper comparison is the goal, report what was visible in that specific storefront and mark fulfillment unknown.

[TubeText TikTok Shop Product Scraper](https://apify.com/tubetext/tiktok-shop-product-scraper) documents public product data; it is not warehouse administration or a Shopify sync integration. This example is static and does not change inventory or test any account.
