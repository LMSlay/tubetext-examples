# Reconcile late freight invoices with order-time product costs

Inbound freight and duty invoices may arrive after merchandise has been received and some units sold. A current supplier price or current catalog cost cannot establish the cost captured on an earlier order.

[Shopify's cost-per-item guidance](https://help.shopify.com/en/manual/products/details/product-pricing/cost-per-item) explains that a variant's cost is captured when an order is created; editing that value later does not revise the cost of earlier orders. The [profit reports documentation](https://help.shopify.com/en/manual/reports-and-analytics/shopify-reports/report-types/default-reports/profit-reports) also notes that sales without recorded costs are not included in the product profit report and that discounts and refunds affect net sales. Check the specific report, not just the current margin displayed on a product.

## Keep these separate

- Current supplier offer: price, currency, variant, minimum quantity, time and source.
- Authorized purchase and shipment: actual supplier invoice, batch, receipt quantity and inbound cost estimate.
- Late invoice: actual freight or duty amount, currency, covered shipment, the estimate it replaces and a documented allocation basis.
- Historical order: the variant cost recorded at order creation, quantity, net sale amount and date.
- Reconciliation: the difference between estimated and actual costs, separated by affected sold and remaining units for review under your accounting policy.

Do not assign a new invoice to unrelated shipments or use the current offer price to rewrite older sales. If the receipt quantity or covered batch is unknown, keep the allocation unresolved rather than assuming zero freight or spreading it across everything.

## Invented example, no live accounting system

A single homogeneous receipt of 100 units has a merchandise cost of USD 7 per unit and an estimated inbound cost of USD 1 per unit. For this example the merchant chooses to record USD 8 in the order-time product cost field. Thirty units sell before the final invoice. The invoice for the entire batch arrives at USD 200, replacing the USD 100 estimate.

| Field | Value |
|---|---:|
| Receipt units | 100 |
| Estimated total inbound cost | $100 |
| Actual total inbound cost | $200 |
| Difference | $100 |
| Difference per receipt unit | $1 |
| Already sold / remaining | 30 / 70 |
| Difference allocated to sold units | $30 |
| Difference allocated to remaining units | $70 |

The corrected illustrative batch cost is $9 per unit. The historical Shopify orders still have their $8 recorded cost if that was the value when they were created. A separate reconciliation explains the $30 difference for the sold units and $70 for the remaining units. Allocating the entire $100 over only 70 remaining units would add approximately $1.43 each, incorrectly placing the earlier sold units' share there in this example. Do not count the original $100 estimate and the final $200 invoice together as $300 of freight.

If another receipt is mixed in, or units have different value, weight or duty classifications, use the actual invoice scope and an approved allocation policy. This fixture assumes the same product and uniform costs; it is not a prescribed inventory valuation or tax accounting method.

## Where TubeText fits

[AliExpress Search Scraper](https://apify.com/tubetext/aliexpress-search-scraper) documents public keyword search cards including observed price, sold counts, ratings and shipping information. For authorized sourcing research, use a current observation to identify candidate offers. It is not a supplier invoice, inbound freight quote for your purchase, customs record, historical cost ledger, or a Shopify order integration. Keep the commercial and accounting reconciliation in the merchant's authorized order and finance systems.

This is an invented arithmetic example, not a live Actor run, accounting entry, or guaranteed margin calculation for an actual business.
