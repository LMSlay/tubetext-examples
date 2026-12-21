# Keep three different AliExpress delivery dates separate

A shipping estimate helps shortlist a supplier. It does not set the deadline for a coupon or a non-delivery refund.

| Record | What it answers |
| --- | --- |
| Listing estimate, with the destination, SKU, shipping option and capture time where available | When the item appeared likely to arrive while sourcing. Missing checkout context means the estimate is not comparable. |
| Latest estimated date or countdown in an eligible order's details | When a late-delivery coupon may be requested under the Fast Delivery program. A coupon is not a cash refund. |
| Shipment date and the product-specific non-delivery period for that order | When a non-delivery refund may be requested under the applicable terms. A lost-in-transit claim is a separate case. |

[AliExpress's Fast Delivery terms](https://cdn.contract.alibaba.com/terms/c_end_product_protocol/20240529164446731/20240529164446731.html) describe these remedies for participating items. Verify the actual order's eligibility and terms; don't assign a universal number of days.

**Fictional example:** The product card said June 8, the order details said June 12, and the eligible refund window uses a separate shipping-based threshold. On June 13, mark the delivery as past the order estimate. Check whether the coupon request is available; don't log a refund as due or received.

Use the [TubeText AliExpress search output](https://apify.com/tubetext/aliexpress-search-scraper/output-schema) for the listing snapshot only. A public estimate does not expose order eligibility, tracking or an approved remedy. The example did not place an order, submit a claim or run the Actor.
