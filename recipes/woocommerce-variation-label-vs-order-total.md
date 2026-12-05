# When the WooCommerce order amount is right but the variation is wrong

A storefront price, a selected variation, and a captured payment answer different questions. [WooCommerce variable products](https://woocommerce.com/document/variable-product/) can have different prices per option, and the shop view can show a price range. Neither the first price in that range nor the total charged tells you which variation the customer chose.

## One synthetic order, two possible outcomes

Imagine a subscription with Basic at $20 and Studio at $80. Checkout records the customer selecting Studio (variation 312). A $20 coupon gives a $60 payment in this example, which has no tax, shipping or other lines.

| Stored order line | Result |
| --- | --- |
| Variation 312, Studio, $80 subtotal, $60 after discounts | Selection and stored line agree. The price difference is explained by the coupon. |
| Variation 311, Basic, $80 subtotal, $60 after discounts | Same amount, wrong variation. Check where the checkout selection was converted to the order line, not whether the gateway charged $60. |
| Variation missing, $60 after discounts | Selection is unverified. Don't fill it in from price or the first available variation. |

Use the authorized order record: [WooCommerce exposes the variation ID, quantity, subtotal before discounts, and line total after discounts](https://woocommerce.github.io/woocommerce-rest-api-docs/#order-line-items-properties). Reconcile the line identity with the recorded checkout selection. Compare the captured amount with the whole order after discounts, taxes, fees, and shipping; don't compare it with a product's current shelf price. If the ID is correct but the label is wrong, inspect the display or the stored line metadata separately.

[TubeText's public idealo offer scraper](https://apify.com/tubetext/idealo-price-scraper) is useful for comparing advertised prices across sellers. It cannot tell which WooCommerce option a customer selected, read their order, or confirm a payment. This example uses fictional records; no checkout, refund or Actor run was performed.
