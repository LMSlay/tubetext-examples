# Separate AliExpress discovery prices from verified variant availability

A product feed can be useful for finding candidates, but a product-level offer is not a sellable SKU. In one [developer discussion](https://www.reddit.com/r/dropship/comments/1xrr6mj/how_do_stores_that_list_the_whole_aliexpress/), the author reports that a recommendation feed returned one price per product without stock. Their app's variant-detail calls were limited. Those measurements are self-reported and should not be treated as universal API limits.

## Keep the two sources separate

For a permitted product-research use, the [TubeText AliExpress Search output schema](https://apify.com/tubetext/aliexpress-search-scraper/output-schema) documents `productId`, `price` (lowest variant), `currency`, `shipTo`, `shipFrom`, `freeShipping`, `priceIsNewShopperDeal`, and row status. Search results do not establish the exact variant, quantity available, regular purchase price, or checkout total. A blank price or stock is **unknown**, not zero. A search result that disappears is not evidence that it is sold out. New-customer deals must not be treated as recurring supplier costs.

Only use data sources and uses you are entitled to access. [AliExpress Terms of Use, §3.2](https://terms.alicdn.com/legal-agreement/terms/suit_bu1_aliexpress/suit_bu1_aliexpress202204182115_66077.html) restrict systematic collection and commercial use without permission. This checklist is for evaluating a small set of already authorized records, not making a whole-catalog mirror, evading API quotas, or automatically updating a store. For catalog operations, obtain an approved API or supplier permission for that purpose.

For your own product records, [Shopify variants](https://help.shopify.com/en/manual/products/variants/) are individual combinations of options; [inventory](https://help.shopify.com/en/manual/inventory-and-locations/adjusting-inventory/viewing-inventory) is managed by variant and location. Keep your internal SKU stable and separately verify the supplier variant ID, variant options, destination, actual buyer-price basis, currency, shipping, quantity and observation time against the authorized supplier source.

## Reconciliation checklist

Compare each candidate against the exact variant and destination. Keep the original discovery record unchanged so the cause of a difference is visible.

| Field | Discovery record | Verified supplier record |
| --- | --- | --- |
| Product identity | Product ID, URL | Product ID plus exact variant ID/options |
| Price | Displayed lowest price; promo flag | Current applicable variant unit price |
| Shipping | Badge or origin if shown | Applicable quote to the requested destination |
| Inventory | Not established by search | Available quantity for the exact variant |
| Context | Currency, ship-to, observation time | Same currency and destination; freshness policy |
| Status | ok / no_results / error | Verified, unavailable, stale or unknown |

## Example: six fictional candidate records

Assume a buyer wants a black size M item to Germany in EUR, needs two units, and applies a hypothetical 24-hour verification window. Shipping and unit price are for the exact order quantity; taxes and other fees are outside this calculation.

| Case | Displayed price | Authorized variant evidence | Decision |
| --- | ---: | --- | --- |
| A | €5 | Black M €8 × 2, €3 shipping total, 8 available, 2h old | €19 subtotal; candidate passes these checks only |
| B | €4 new-shopper | No regular price | Unknown regular cost; no sellable update |
| C | €5 | Only blue M confirmed at €6 | Exact variant not verified |
| D | €5 | Black M €8, stock zero, 2h old | Confirmed unavailable for this observation |
| E | €5 | Black M €8, quantity 8, 30h old | Stale; refresh authorized evidence before relying on it |
| F | not seen | No result from the current search | Search visibility unknown; do not write zero inventory |

An applicable supplier quote with a missing shipping fee remains incomplete; the shipping badge cannot fill it. A quote for another country or currency is not an exact match. A listing with the right variant but only one available unit does not cover a two-unit requirement. None of these examples proves purchase eligibility, checkout price, confirmed delivery or inventory at your Shopify fulfillment location.

Record the reason for every hold and distinguish failed lookup, outdated quote, missing data, and confirmed zero quantity. Do not let a search result overwrite verified variant fields. These are static, fictional data examples, not a live Actor test, supplier feed, or store synchronization.
