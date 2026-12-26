# A delivery estimate is not a tracking event: preserve corrections and carrier handoffs

A December 2026 [buyer discussion](https://www.reddit.com/r/Aliexpress/comments/1yr5iew/aliexpress_delivery_issue_in_canada_uniuni_has/) describes a roughly CAD 500 order with a carrier receipt, a later warehouse update and then no meaningful updates by the expected delivery date. Another parcel reportedly arrived normally. This is one person's account, not evidence that a parcel was lost, refunded, or that all shipments through that carrier were delayed.

For a merchant researching alternative suppliers, keep the **listing promise**, **individual shipment evidence**, and **payment/refund status** separate. A price comparison cannot answer whether the same order was actually delivered.

## An example worksheet (all values below are invented)

| Package identity | Carrier + tracking alias | Claimed event time (UTC) | First observed (UTC) | Event or estimate | Evidence state |
|---|---|---|---|---|---|
| P1 | Carrier A / test-77 | Dec 10 10:00 | Dec 10 10:05 | Label created | Label only |
| P1 | Carrier A / test-77 | Dec 11 11:00 | Dec 11 11:20 | Received | Carrier asserted receipt |
| P1 | Carrier A / test-77 | Dec 13 12:00 | Dec 14 08:00 | At local facility | Carrier asserted location |
| P1 | Carrier B / test-95 | Dec 13 13:00 | Dec 16 09:00 | Handed over | Mapping confirmed for this fixture only |
| P2 | Carrier A / test-77 | Nov 20 16:00 | Dec 16 09:00 | Delivered (older shipment) | Different package; exclude from P1 |

At Dec 15 00:00 UTC, the handoff row was not yet visible. Do not retroactively include it in a report of what was known on Dec 15. The Nov 20 delivery is not evidence of P1 delivery, even though it shares a carrier and tracking alias.

Separately, the listing said Dec 16–18, and the seller later estimated Dec 20. Record both as dated forecasts, not events. A missed estimate and a stale scan may warrant checking the merchant's authorized order channel; neither proves theft, damage or loss.

## Keep these fields and rules

- Use an order-line/package mapping confirmed by the merchant or authorized shipment record. A raw tracking number alone may be reused, and a carrier name may be auto-detected incorrectly. Keep aliases rather than merging unrelated packages. [Shopify tracking troubleshooting](https://help.shopify.com/en/manual/fulfillment/setup/order-status-page/order-tracking) documents both risks.
- Keep claimed event time, source, first-observed time, raw wording and version. A correction is new evidence about an old event, not an excuse to replace the historical record silently. The [GS1 EPCIS standard](https://ref.gs1.org/standards/epcis/) distinguishes event time from repository record time and supports explicit error declarations. This is a useful data-model reference; it does not establish that the example carrier uses EPCIS.
- Keep planned delivery dates outside the event stream. A label is not receipt; arrival at a sorting facility is not recipient delivery. [UniUni's FAQ](https://www.uniuni.com/faqs/) separates merchant processing, physical receipt, estimated date and delivery confirmation.
- Keep proof of delivery, recipient confirmation, refund decision and actual refund credit separate. When the carrier asserts delivery but the recipient disputes it, record a delivery discrepancy, not a verified loss.
- At reporting cutoff T, use only rows first observed by T. A later correction may revise current state without changing earlier knowledge. Preserve the superseded row and the correction link.

For example, if a Dec 21 correction says the Dec 13 handoff attribution was wrong, the Dec 16 report still contains the original assertion. The Dec 22 report should mark that assertion superseded, with location or new carrier unknown until further evidence. Do not reset the package's history.

## Where product search fits

[TubeText AliExpress Search Scraper](https://apify.com/tubetext/aliexpress-search-scraper) documents keyword search results with product ID, listing price, ship-from country, badges and displayed delivery estimate. It is a product-research input, not an authenticated customer-order or carrier-tracking system. A displayed delivery estimate or ship-from country cannot verify parcel scans, delivery confirmation, dispute status or a refund. Use only source data you have permission to collect and reuse; [AliExpress terms](https://terms.alicdn.com/legal-agreement/terms/suit_bu1_aliexpress/suit_bu1_aliexpress202204182115_66077.html) restrict systematic collection and commercial exploitation without permission. No live collection or shipment lookup was performed for this example.

Before choosing a supplier, separately record comparable product data, verified lead-time performance from authorized historical shipments, sample count, unresolved packages, and the eventual refund outcomes. Never replace unknown shipment results with the listing's promise.

*TubeText Labs — static workflow example; no live carrier, marketplace or Actor run.*
