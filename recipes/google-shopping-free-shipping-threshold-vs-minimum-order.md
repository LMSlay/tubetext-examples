# Separate Google Shopping’s free-shipping threshold from a minimum order

“Free shipping over $50” does not necessarily mean you cannot place a $30 order. Likewise, “minimum order $25” does not tell you whether shipping is free. Compare these as separate conditions before ranking public offers by delivered price.

[Google Merchant Center’s free-shipping threshold](https://support.google.com/merchants/answer/14768922?hl=en) states when a normal shipping charge stops applying. Its [minimum order value](https://support.google.com/merchants/answer/16989009?hl=en) describes an order restriction. Check the country and currency for both. Do not transfer terms between two sellers or between markets.

## A synthetic comparison

Assume the same US destination and one identical product. The examples exclude tax; they are not checkout quotes.

| Offer or basket | Item subtotal | Terms | What to record |
| --- | ---: | --- | --- |
| A, one item | $30 | Minimum $25; $6 standard shipping; free above $50 | Orderable under these terms; $36 before tax |
| B, one item | $33 | No minimum; standard shipping $0 | $33 before tax; wins for one item |
| C, one item | $29 | Minimum $35; shipping $0 | Not orderable on its own; exclude rather than report a winning $29 total |
| A with a $22 item you already need | $52 | Both items count toward the $50 threshold | $52 before tax for that basket; not a $30 delivered single-item offer |

At the exact threshold, or if a coupon applies, check what the seller actually counts and whether the condition is inclusive. Do not pad a cart just to make the original comparison look cheaper.

Start with the item price and shipping terms displayed in your offer snapshot, then verify basket and destination terms separately. For an adjacent marketplace example, see [how to compare idealo totals with shipping](idealo-compare-price-including-shipping.md). If the comparison lacks either the shipping charge or the eligible basket subtotal, label the delivered total unknown rather than assuming zero shipping. These are synthetic calculations, not claims about fields returned in every result or final checkout prices.
