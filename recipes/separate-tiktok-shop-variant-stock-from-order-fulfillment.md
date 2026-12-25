# Separate TikTok Shop variant stock from order fulfillment

A public product page can show stock while one variant is unavailable, or show stock after a previously placed order encounters a fulfillment problem. These are different observations, not proof of why a particular order was canceled.

## Keep three different records

| Record | Scope | Useful fields |
| --- | --- | --- |
| Public product snapshot | Product and specific SKU, market and capture time | Product ID, options, observed stock and availability |
| Authorized seller inventory | Specific SKU, warehouse/market and time | Available, locked, backorder/warehouse stock, inventory events |
| Authorized order record | Specific order line and its own state | Selected SKU, quantity, order date, fulfillment status, cancellation requester/reason, payment/refund events |

TikTok Shop's US [stock management guide](https://seller-us.tiktok.com/university/essay?knowledge_id=4186564050126593) differentiates total warehouse/backorder stock, sale-available stock and stock reserved for campaigns, creators or orders. Warehouse, destination restrictions and inventory changes matter. Do not equate a product-level public count with available units for a particular SKU or order.

## Fictional observations

The quantities are illustrative and the product is invented.

| Snapshot | Red SKU | Blue SKU | Product total | Existing blue order |
| --- | ---: | ---: | ---: | --- |
| A, 09:00 | 12, available | 0, unavailable | 12 | Unknown |
| B, 14:00 | 12, available | 5, available | 17 | Seller reports not fulfilled |
| C, 17:00 | 10, available | Unknown | Unknown | Unknown |

At A, the product total is 12, but the observed blue SKU stock is zero. At B the blue SKU is displayed as available; that still does not establish whether any unit was reserved for a specific order, available to its shipping destination, or why fulfillment has not occurred. Do not substitute today's quantity for the transaction-time allocation. At C, unknown is neither zero stock nor proof of availability. The sum of partial variant counts is not a verified product total.

For a multi-item order, check each ordered SKU and quantity separately against its current order-line state. Seller cancellation of one line is not evidence that all other lines were canceled. Keep stock observations and order events on separate clocks; match exact IDs and source scope, not product title alone.

## If there is a request to cancel

The US [TikTok Shop cancellation policy](https://seller-us.tiktok.com/university/essay?knowledge_id=3253210454181634) permits sellers to cancel in defined stock-related cases and notes possible effects on seller-fault cancellation rate. It also prohibits asking the customer to cancel because of seller-side stock problems. Partial cancellation and fulfillment of remaining items are handled separately. A public count cannot establish whether that rule applies to a particular interaction.

Check the actual cancellation requester and reason in the official order and messages. Keep the timestamp, affected line and payment/refund status from the authorized record. Confirm the current applicable platform policy and use official in-app support if the account shows an unresolved issue. Do not infer a scam, automatically assign responsibility, change order state, or promise a refund from listing data. This is a data-audit checklist, not legal or refund advice.

## Mapping to TubeText

The [TikTok Shop Product Scraper output schema](https://apify.com/tubetext/tiktok-shop-product-scraper/output-schema) documents `status`, `productId`, `skus` (including `skuId`, options, stock and availability) and `totalStock` (across variants). Optional or unavailable fields must remain unknown. Capture public product observations within authorized uses and store your own market and observation timestamp. The public output does not guarantee checkout availability, warehouse allocation or order fulfillment, and does not expose the buyer's reservation, cancellation initiator, refund receipt or seller fault metrics.

Use the product snapshot for comparisons of observed listing data, not to replace Seller Center or buyer order records. For a real run see [current pricing](https://apify.com/tubetext/tiktok-shop-product-scraper/pricing); no Actor, order cancellation or payment was made for this static example.
