# Compare the same buyable Shopify variant, not the product’s lowest price

A product card can show a genuine “from $29” while the size you want costs $49. Use the card range to browse, then compare the variants that match the shopper's choices.

Shopify's [Storefront Product](https://shopify.dev/docs/api/storefront/latest/objects/Product) exposes a product-level `priceRange` and variants. [ProductVariant](https://shopify.dev/docs/api/storefront/latest/objects/ProductVariant) exposes its own `selectedOptions`, `price`, `availableForSale`, and `currentlyNotInStock`. A variant can be out of stock yet still available to order; show that separately rather than calling it in stock. These API fields are for a merchant's authorized catalog or a documented integration, not a guarantee of what a public comparison crawler can see.

## Worked example: one medium item in USD

| Product | Displayed minimum | Medium variant |
| --- | --- | --- |
| A | $29 (small, sold out) | $49, available |
| B | $39 (medium, available) | $39, available |

A wins on the product-card minimum, but B wins for the requested size on item price alone. If B’s medium is a backorder, keep the $39 label and the backorder label together. If the shopper needs immediate shipment, don’t rank a backorder as an immediate-shipment option. Neither API availability nor item price confirms checkout stock, delivery date, shipping, or tax.

1. Match all material options, e.g., size, pack quantity, and condition. Keep the exact variant ID or visible variant URL so a later check still points to the same item.
2. Compare under the same buyer market, currency, and observation time. If a matching option or its price can't be confirmed, show that explicitly; don't fall back to the product-card minimum.
3. If you only have a public discovery snapshot, use it to shortlist and verify on the seller page. Keep missing, unavailable, and backorder separate. See also [verifying a variant link](shopify-sale-card-variant-deep-link.md) and [backorder vs stock](shopify-variant-backorder-vs-shippable-stock.md).

These are fictional prices. No merchant catalog, checkout, or product run was tested. [TubeText idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper) is a separate public offer discovery option; an idealo result alone does not supply the merchant's full variant catalog. Check its current pricing before running.
