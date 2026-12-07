# Distinguish a TikTok Shop promotion purchase limit from SKU stock

“Limit 2 per customer” is not “2 left in stock.” Keep customer limits, promotion inventory and SKU stock in separate fields when you compare product offers.

[TikTok Shop's US LIVE Flash Sale documentation](https://seller-us.tiktok.com/university/essay?knowledge_id=8843457458308910) distinguishes how many units are allocated to the promotion from how many one customer can buy. The promotion allocation cannot exceed the product's stock. Separately, TikTok documents that [some LIVE exclusive prices](https://seller-us.tiktok.com/university/essay?knowledge_id=6810061071615758) can have purchase limits without locking stock. Record the promotion type instead of assuming every LIVE offer reserves inventory.

## Audit one selected SKU

In this **fictional** example, a blue medium SKU has 50 units shown in the inventory snapshot, 12 allocated to a flash sale, and a two-unit cap per customer. An order for three cannot all qualify at the flash-sale price under that cap. That does not show there are only two units left, or that the third unit can definitely be purchased at regular price. Current promotional inventory can also be lower than the original allocation.

Keep the exact product and SKU, channel, captured time, currency, visible unit price, promotion type, customer cap, and stock source. Label any unknown promotion limit or remaining amount as unknown. An offer snapshot is not a checkout guarantee, and a change in stock is not by itself a completed sale.

The [TubeText TikTok Shop Product Scraper](https://apify.com/tubetext/tiktok-shop-product-scraper) documents product details with selected SKU prices and stock information where available. Use a product-detail snapshot for what it reports. Check the live offer or owned promotion settings separately for a purchase cap; do not assume the Actor verifies personalized promotion eligibility or remaining promo inventory from a stock field. This is a static example, not a live Actor run or order test.
