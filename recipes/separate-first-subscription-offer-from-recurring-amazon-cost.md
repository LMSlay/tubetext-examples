# Compare Amazon subscription offers without treating the first price as a recurring price

A discounted Subscribe & Save offer can make a listing look cheap today while the amount on a later shipment is different. In a replenishable-product comparison, distinguish what the public listing displays from what a buyer paid. This checklist concerns the Amazon.com US program; verify the local program separately for other marketplaces.

Amazon's [Subscribe & Save help](https://digprjsurvey.amazon.com/csad/help/node/GJ2LTMLFGGMH67M7) describes price and discount changes between shipments and the order reminder. Its [program terms](https://digprjsurvey.amazon.com/csad/help/node/GWFU7NECYFLW6M6U) distinguish the processing-day item cost, applicable discount, tax, delivery charges and fees. Temporary subscription offers are subject to their conditions and dates. A public first-order offer therefore is not a fixed future price.

## Preserve three different observations

- **Public offer snapshot**: marketplace, exact ASIN/variant/pack, seller if known, currency, time, price and displayed discount or coupon terms. Mark the purchase mode explicitly (one-time, first subscription delivery, recurring eligibility or unknown).
- **Upcoming order evidence**: a buyer's own authorized reminder or order confirmation, including the matched item, quantity, offer conditions, and date. This is not yet evidence of payment.
- **Completed order evidence**: the buyer's authorized invoice or receipt showing item total, discount, quantity, tax, shipping and fees. Retain the source and order status, not customer identifiers.

Compare the intended quantity and same pack, market, seller and price scope. Do not extrapolate a first-order-only coupon across a year's deliveries; do not apply an unknown coupon automatically. Missing evidence remains unknown.

## Fictional example in USD

Assume the same pack and one unit each time, same seller, and all listed numbers in the example are item subtotals before tax and shipping. These are invented numbers, not observed marketplace prices.

| Delivery | Comparable one-time quote at relevant observation | Subscription offer/reminder | Hypothetical completed invoice | Classification |
| --- | ---: | ---: | ---: | --- |
| 1 | $20.00 | $15.00 initial offer | $15.00 | $5 below quote |
| 2 | $22.00 | $21.00 renewal reminder | $21.00 | $1 below quote |
| 3 | $23.00 | Unknown | Unknown | No supported difference |

Across the two matched completed example shipments, the subscription item subtotals are $36 and the contemporaneous one-time reference quotes sum to $42. The observed subtotal gap in this **fictional comparison** is $6, not $5 times three or a guaranteed annual saving. The one-time references are quotes, not completed alternative transactions. The third shipment, final all-in costs and future price remain unknown.

If a real buyer wants to reconcile a shipment, the relevant evidence is their own order reminder and actual invoice, including taxes and fees. If the analysis is for a merchant comparing competitors, use public offer observations only; never infer an unseen buyer's subscription price, renewal rate, margin or order history.

## Existing product field mapping

The [TubeText Amazon Product API](https://apify.com/tubetext/amazon-product-search-scraper) [output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) documents `asin`, `country`, `price`, `priceText`, `listPrice`, `currency`, `coupon`, `delivery` and optional detail/seller information. These describe visible data, not a verified recurring-subscription quote, purchase eligibility, private reminder or invoice. The published schema does not specify a distinct first-delivery price and recurring billed price. Record a purchase-mode field in your own analysis only when independent authorized evidence supports it.

Use applicable platform terms and lawful, authorized data. Do not collect private order details without the buyer's permission or bypass access restrictions. This is a static synthetic checklist, not an Actor run, checkout, or assurance of subscription savings. Product, detail and Actor Start charges can apply; consult [current pricing](https://apify.com/tubetext/amazon-product-search-scraper/pricing).
