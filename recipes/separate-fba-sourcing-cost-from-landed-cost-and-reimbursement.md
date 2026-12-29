# Separate FBA sourcing cost from landed cost and reimbursement

If Amazon reports an inventory unit lost before it was sold, the retail price shown on the listing is not the amount you should automatically expect back. The same applies to the cost of moving a unit from a factory to FBA.

## Three different numbers

- **Sourcing cost:** amount paid for the product itself or the actual cost of producing it. Under the US FBA reimbursement policy, applicable sourcing cost does not include freight, handling or customs duties.
- **Landed cost:** acquisition plus the freight, duties and other appropriate inbound costs that your business actually incurred.
- **Reimbursement:** amount determined for an eligible claim under its specific circumstances. For a qualifying pre-order loss or damage, sourcing cost matters; if a customer order was already refunded or replaced, the calculation can instead depend on the original refund/replacement and relevant fees. Unsellable inventory may have reduced estimated value. Review the current policy and the actual reimbursement event, rather than treating every case as identical.

## Worked illustration (USD)

Imagine one sellable unit lost before any customer order, a sourcing cost of $8.00 accepted by Amazon, and these **synthetic** costs:

| Line | Amount |
|---|---:|
| Product from supplier | $8.00 |
| Freight allocation | $1.20 |
| Customs duty | $0.75 |
| Handling allocation | $0.30 |
| Landed cost | $10.25 |
| Public price | $24.99 |
| Hypothetical eligible pre-order reimbursement | $8.00 |
| Unrecovered landed cost | $2.25 |

For 12 separately eligible units, the example produces a $96.00 reimbursement against $123.00 landed costs, leaving $27.00 unrecovered. This is not a promise that Amazon will approve or pay those amounts.

Now consider a different unit with an eligible customer return claim, an actual $24.99 customer refund or replacement price and applicable fees of $7.50. Under those assumed facts, the arithmetic is $17.49. It is not the same claim as the pre-order loss and should not be added to it for the same unit. The actual amounts and eligibility must come from the seller's own order and reimbursement records.

## Reconcile rather than guess

1. Use the correct marketplace, FNSKU, dated inventory adjustment and claim type. Keep the public ASIN as a reference rather than a unique warehouse-unit identity.
2. Match the purchase invoice to the product, quantities and actual sourcing cost. Keep freight, duties and handling separately visible in the internal ledger. If Amazon used an estimated cost, inspect the Manage Your Sourcing Cost page and follow its proof-of-value requirements.
3. Distinguish the expected, approved, paid and reversed amounts. A previously lost unit can be found later; reconcile any subsequent inventory or reimbursement adjustment instead of counting the same loss twice.
4. Check the applicable local policy and claim window. Preserve documents privately, and do not submit fabricated or unrelated invoices.

[TubeText Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper) can provide documented public product observations (price, ASIN and optional listing details). The [output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) does not establish access to private seller cost data, FBA reimbursement records, claim eligibility or payment. Use your authorized seller records for those fields. This is a static arithmetic example; no Seller Central account, claim or live product run was tested.

Sources, checked 2026-12-29:
- [Amazon US FBA inventory reimbursement policy](https://sellercentral.amazon.com/help/hub/reference/external/G200213130?locale=en-US)
- [Amazon Manage Your Sourcing Cost](https://sellercentral.amazon.com/help/hub/reference/external/GN655EHATZUVWBC3?mons_sel_locale=en_US)
- [Amazon FBA customer return claims](https://sellercentral.amazon.com/gp/help/external/G9N934L7Y4SFWPJ4?locale=enUS)
