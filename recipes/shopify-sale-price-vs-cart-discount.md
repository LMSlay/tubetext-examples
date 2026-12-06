# Shopify sale price vs automatic discount: which one did you observe?

I maintain TubeText. These baskets and amounts are fictional; no checkout, purchase, or Actor was run.

[Shopify sale pricing](https://help.shopify.com/en/manual/products/details/product-pricing/sale-pricing) uses a current variant price and a higher compare-at price. A [cart or checkout discount](https://help.shopify.com/en/manual/discounts/discounts-faq) applies on top of eligible items under its own rules. A crossed-out price or promo banner doesn't tell you whether a second reduction will apply.

| Same fictional market and variant | What to record |
| --- | --- |
| Product shows $60, compare-at $80 | $60 observed item price; $80 displayed reference, not verified historical payment |
| Sign says “$10 off orders over $100”; cart holds one $60 item | Don't subtract $10 from the one-item comparison |
| Cart holds two $60 items and shows a verified $10 order discount | $110 merchandise subtotal after that basket discount, before shipping and tax; not an unconditional $55 price |

1. Record variant, market, currency, quantity and time. If the theme links to the wrong option, [verify the selected variant first](shopify-sale-card-variant-deep-link.md).
2. Keep the product-page observation separate from any cart discount you can actually verify. Retain the minimum spend, required items, promotion code or eligibility if available. If the discount wasn't verified, mark it unknown rather than assuming it stacks.
3. Compare carts on like terms, including shipping and taxes when they are applicable. Keep order discounts separate from line prices before doing any per-item estimates.

[TubeText's idealo offer scraper](https://apify.com/tubetext/idealo-price-scraper) provides public price observations. It doesn't confirm a Shopify checkout discount, an order total, or a shopper's eligibility.
