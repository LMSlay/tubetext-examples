# Check which Shopping items count toward a promotion

When a Shopping offer says “$10 off $60,” save the listed item price unchanged. Whether the promotion applies depends on which products qualify and what the merchant counts toward the minimum.

[Google’s promotions specification](https://support.google.com/merchants/answer/2906014) separates product eligibility from redemption limits. For a promotion that targets specific items, a merchant can use product filters or map the promotion ID to product rows. If the merchant uses both, the item must satisfy both. The [minimum purchase amount](https://support.google.com/merchants/answer/13837705) is a separate condition.

## Work through a mixed cart

Suppose a fictional merchant offers $10 off when **eligible items alone** total at least $60 before tax or shipping. It sets both a brand filter and an explicit promotion ID:

| Product | Listed price | Matches brand filter? | Mapped to promotion? | Counts in this example? |
|---|---:|---|---|---|
| Black headphones | $54 | Yes | Yes | Yes |
| Silver headphones | $56 | Yes | No | No |
| Case | $12 | No | Yes | No |

- Black headphones plus the case: $66 cart subtotal, only $54 eligible. Pre-tax and before shipping, the cart still costs $66.
- Two black headphones: $108 both in the cart and eligible. With one $10 discount under these fictional terms, the result is $98 before tax and shipping.
- Silver headphones plus the case: $68 in the cart, no eligible items. Don't substitute silver just because the product title is nearly the same.

The eligible-subtotal rule belongs to this fictional offer. For a real offer, verify whether the merchant counts all items or only eligible ones and whether other conditions apply. Do not infer the threshold basis from a badge alone.

If you own the feed, compare the exact variant ID with the filters and mapped IDs. For a public comparison, keep the observed price, variant, store, currency, capture time and offer link. Put any verified cart-based discount in a separate column. If a term is missing, use “eligibility unknown” rather than subtracting the discount. A public offer snapshot such as [TubeText’s idealo export](https://apify.com/tubetext/idealo-price-scraper) can provide a starting price in supported markets; it does not read private promotion mappings or confirm checkout.

This is a fictional price check. No merchant feed, checkout, or Actor run was performed.
