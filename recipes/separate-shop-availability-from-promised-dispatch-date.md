# Distinguish a marketplace delivery promise from your own product's availability date

A seller comparing marketplace offers may see "delivery January 15" next to a product. That observation does not tell you when your own backordered unit will leave the warehouse. Copying it into a product feed can produce an inaccurate shipping commitment.

The purpose of this checklist is to separate competitive observations from data you can use for your own catalog.

## Keep three separate records

| Record | What it describes | Evidence |
|---|---|---|
| Observed marketplace offer | Customer-facing availability text, shown delivery estimate, price and seller at observation time | The exact product, marketplace, variant and visible offer, where you have permission to collect the data |
| Own stock and ordering policy | Whether you accept orders for the exact variant, whether it has been released and whether it can be fulfilled immediately | Your authorized inventory and order-policy sources |
| Own expected dispatch date | When a preorder or backorder is expected to ship | Your supplier or fulfillment plan for that variant, with current date and timezone |

Do not replace the second or third record with the first. Arrival at a customer's address differs from dispatch and can depend on region, shipping method and offer. A text delivery estimate is not proof of warehouse stock, a supplier commitment or actual arrival.

## Validate your own Merchant Center offer

Google's [availability](https://support.google.com/merchants/answer/6324448) and [availability date](https://support.google.com/merchants/answer/6324470?gl=US&hl=en) documentation distinguishes order acceptance from readiness to ship:

- `in_stock`: your offer can be ordered and you can fulfill it under the advertised shipping terms.
- `out_of_stock`: you are not accepting orders for this offer or it is not available for purchase.
- `preorder`: you accept orders for an item not released yet.
- `backorder`: you accept orders even though an existing item is unavailable now.

For preorder and backorder offers, provide the expected shipping date using the feed's `availability_date` attribute, derived from your own operations. Google documents a date-time with timezone, up to one year ahead; it also allows an estimated date when exact timing isn't confirmed. Do not supply an unsupported promise merely to clear a validation error. The landing page, checkout, feed and structured data should agree, including the particular variant and delivery regions.

A [historical WooCommerce enhancement request](https://github.com/woocommerce/woocommerce/issues/59884) reported missing availability dates when sending backordered products to Merchant Center. The core request was closed as not planned in July 2025; a maintainer pointed to Google for WooCommerce. This is a real integration concern, not proof that all current WooCommerce installations have the problem. If your feed is rejected, inspect your own integration settings and exact submitted item first, rather than buying a scraping tool or editing unrelated fields.

## Illustrative acceptance scenarios

The following products, dates and storefront observations are fictional. They are not live offers.

| Exact variant | Your verified status | Competitor observation | Expected handling |
|---|---|---|---|
| Blue small | Existing item; available now and orderable | "Arrives Jan 15" | Use your in-stock status; do not copy their date |
| Blue medium | Existing item; orderable, replenishment planned, ship Jan 20 | "Arrives Jan 15" | Backorder; use your Jan 20 dispatch estimate |
| Green small | Upcoming release, orders accepted, expected ship Feb 3 | "Available now" | Preorder; use your Feb 3 expected ship date |
| Green medium | No orders accepted | "Arrives Jan 15" | Out of stock for your offer |
| Red small | Existing unavailable item, orders accepted, no credible date | "Ships Jan 12" | Backorder state known, your availability date unresolved; confirm your fulfillment plan before publishing |
| Red medium | No matching variant evidence | "Arrives Jan 15" | Unknown; inspect exact SKU, no inherited availability or date |

For example, the Blue medium feed might carry your supported estimate `2027-01-20T10:00-0500` if the fulfillment plan uses that timezone. That date describes your dispatch estimate, not your competitor's delivery date. Confirm the date-time format required by your particular feed/API and update the landing page when the estimate changes.

## Using an existing product snapshot

For permitted marketplace research, the [TubeText Amazon Product Actor](https://apify.com/tubetext/amazon-product-search-scraper) documents a product snapshot with ASIN, country, price and optional `delivery` text. Its [output schema](https://apify.com/tubetext/amazon-product-search-scraper/output-schema) also lists optional product-detail `availability`, `soldBy` and `shipsFrom`. Retain that text as observed, with the observation time and delivery context if known. If a field is missing, write unknown. These fields are not normalized Merchant Center feed attributes or your own inventory data, and the Actor does not claim access to private seller records or order fulfillment plans.

Use your authorized feed and catalog systems to fix your own status and dispatch dates; marketplace snapshots are for comparison only. Review the applicable marketplace terms and obtain any required authorization before collecting or using third-party data. See [Actor pricing](https://apify.com/tubetext/amazon-product-search-scraper/pricing) for the relevant product, detail and Actor Start events if you elect to run it. No Actor or feed update was performed for this static checklist.
