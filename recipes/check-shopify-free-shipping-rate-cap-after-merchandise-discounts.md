# Check Shopify free shipping eligibility after merchandise discounts

A banner saying "free shipping over €75" is not sufficient evidence that every shipping option at checkout will be free. There can be two separate limits: the discounted merchandise subtotal and the maximum eligible shipping rate.

## Static example

Assume a fictitious store offers an automatic free shipping discount in Germany and France, with a minimum merchandise subtotal of €75 and a maximum eligible shipping rate of €10. The products and customer qualify unless noted. All amounts use the same currency; the other product discount is actually applied and combinable. The rates below are hypothetical checkout observations before the shipping discount.

| Basket | Merchandise after other discounts | Destination | Selected rate | Result for this promotion |
|---|---:|---|---:|---|
| A: €80 products less €10 | €70 | DE | €8 | Below merchandise minimum |
| B: €80 products less €5 | €75 | DE | €10 | Eligible; rate becomes €0 |
| C: same merchandise as B | €75 | DE | €12 | Rate excluded; €12 remains |
| D: same merchandise as B | €75 | NL | €8 | Country excluded |
| E: €65 goods plus €10 purchased gift card | €75 | FR | €8 | Eligible, if the physical goods have that rate |
| F: €70 goods paid partly with €20 existing gift card | €70 | DE | €8 | Below minimum |
| G: €70 goods plus €8 tax | €70 | DE | €8 | Below minimum |

The selected rate matters: B and C are different shipping choices on the same eligible merchandise basket. A paid faster shipping option can still be useful, even though another option is free. The rate cap is not a spending ceiling or a limit on actual merchant shipping expenses.

A €10 gift card purchased as merchandise in E counts toward the minimum. A €20 gift card applied as payment in F does not, and taxes do not qualify either. Before tax, for B the merchandise plus discounted shipping is €75, while C is €87. A headline free-shipping offer alone cannot distinguish these totals.

## Comparison checklist

- Capture the exact variant, quantities, currency, destination and observation time.
- Separate the discounted merchandise subtotal, purchased gift cards, tax, selected shipping rate and payment credits. Document the actual combination of discounts, rather than assuming all advertised codes stack.
- Record shipping rate options individually and their eligibility at the same destination. A missing checkout quote is unknown, not zero. Other discounts or shipping rules may independently affect the final rate.
- For a store selling internationally, confirm market and customer eligibility. The configured minimum in the store currency is converted to checkout currency; for example, at an invented EUR-to-USD rate of 1.10, a €75 minimum would be $82.50. Do not apply an old FX quote as checkout evidence.
- Compare final checkout totals in the same destination, currency and shipping speed. Preserve public offer observations separately from conditional checkout prices.

[TubeText's idealo Price API](https://apify.com/tubetext/idealo-price-scraper) can help record public prices and available shipping observations for supported markets. It cannot verify another store's private discount rules, personalized cart, eligibility or final shipping charge.

References: [Shopify Help Center: free shipping discounts](https://help.shopify.com/en/manual/discounts/discount-types/free-shipping) and [discounts and gift cards in Markets](https://help.shopify.com/en/manual/markets/discounts-and-gift-cards).

All figures are invented to illustrate the distinction. No real cart, Actor run, order or live discount was tested.
