# Reconcile order-line quantity with physical units received

A two-piece pack ordered once and a single-piece item ordered twice can both mean two physical pieces. But the order lines, price per orderable unit, package contents and fulfillment evidence are different. A listing title or a delivered tracking number by itself cannot establish the quantity received.

## Keep the evidence separate

* **Product candidate:** product identifier, listing title, URL, displayed price, currency and observation time. A title may advertise several pack sizes; a price may relate to a different variant.
* **Actual order:** authorized order confirmation, exact selected option, seller-confirmed physical pieces per orderable unit, purchased quantity, and line amount. If pack size is unclear, mark the expected physical count unknown.
* **Shipment:** authorized shipment or packing record, which order line and quantity each parcel contains, its delivery status and any outstanding parcel. Do not multiply the number of tracking identifiers by order quantity.
* **Receipt:** count physical units against the confirmed order line, recording inspection time, evidence and damaged items separately. If a shipment is still in transit, distinguish what has arrived from final fulfillment. An unmatched parcel or unavailable record is not zero.

For identical units, expected physical pieces = confirmed pieces per orderable unit × ordered quantity. A useful source-model analogy is [Google Merchant Center's multipack guidance](https://support.google.com/merchants/answer/6324488?hl=en): a seller-defined group of three manufacturer packs containing four items each represents twelve pieces, yet those two counts have different meanings. That is Google's feed rule, not an AliExpress order schema or a refund policy.

## Fictional receipt table

| Selected option | Pieces per orderable unit | Ordered quantity | Expected pieces | Count received | Outstanding status |
|---|---:|---:|---:|---:|---|
| 2-piece pack | 2 | 1 | 2 | 1 | All shipments delivered, one piece unaccounted for |
| Single piece | 1 | 2 | 2 | 1 | Second documented shipment in transit |
| 2-piece pack | 2 | 3 | 6 | 5 | All shipments delivered, one piece unaccounted for |
| Unclear pack | Unknown | 2 | Unknown | 1 | Cannot reconcile until option confirmed |
| 2-piece pack | 2 | 1 | 2 | 2 | Count matches, one piece damaged |

The first and second rows have the same observed count but different evidence states. In the second row, do not assume a final shortage while another shipment remains open. For the last row, count is correct, not quality. Actual refund eligibility and amount depend on the order, applicable terms and resolution; do not derive a refund from the missing-piece proportion of a search price.

## Field boundary

The existing [TubeText AliExpress Search Scraper](https://apify.com/tubetext/aliexpress-search-scraper) documents search-result records, not order fulfillment. Its [output schema](https://apify.com/tubetext/aliexpress-search-scraper/output-schema) describes product identifiers, title and displayed price (including possible promotional prices). It does not establish the selected SKU, actual order quantity, pack contents, parcel assignments, proof of physical receipt, or dispute outcome. Use only lawfully obtained and authorized existing records or seller-provided exports. Do not collect private order details for public use or infer counts from titles alone.

This is a static illustration. No Actor was run, no marketplace data was collected, and no actual order or refund was verified.
