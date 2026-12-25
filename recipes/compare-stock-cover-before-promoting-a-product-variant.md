# Compare stock cover before promoting a product variant

A recent [D2C advertising discussion](https://www.reddit.com/r/FacebookAds/comments/1yt8fqt/smaller_d2c_teams_how_are_you_tracking_meta/) asks how small teams combine their own Shopify and Meta reports, and whether promotion should be reduced when a SKU is nearing exhaustion. This is a workflow question, not verified purchase or savings. A separate [retail discussion](https://www.reddit.com/r/POS/comments/1ysfbcg/i_oversold_the_same_dress_twice_this_month/) describes unsynchronized shop and online quantities.

## Separate creative research from authorized inventory records

A video may promote a product style when one size or color is unavailable. Public listing availability and a creative's call to action are not a merchant's current fulfillable inventory.

Use authorized merchant exports and a verified mapping between each creative version and the exact variant(s) it promotes. Keep variant ID, fulfillment location, snapshot time, and order time window. Preserve all promoted variants rather than assigning the whole creative to a single SKU.

[Shopify's inventory state definitions](https://help.shopify.com/en/manual/inventory-and-locations/fundamentals/inventory-states) distinguish available units from committed, unavailable and incoming units. On hand includes available, committed and unavailable, but not incoming. Safety stock can be part of unavailable inventory. Do not add it to sellable inventory or subtract it again from an already calculated available quantity.

## Static example: equal stock does not mean equal selling time

Use a complete seven-day history of same-scope net sales in units and a recent verified available quantity. Choose an appropriate demand definition and keep returns, cancellations, stockout days and uncertain replenishment visible.

| Variant | Available | Units sold over seven days | Recent units/day | Indicative stock cover |
|---|---:|---:|---:|---:|
| Blue / S | 20 | 35 | 5 | 4 days |
| Blue / M | 20 | 7 | 1 | 20 days |
| Blue / L | 20 | 0 | 0 | unknown |
| Blue / XL | unknown | 14 | 2 | unknown |

Divide available units by recent daily unit sales only when both are valid and the denominator is positive. This is a constant-demand scenario, not a forecast or replenishment guarantee. Zero sales can reflect stockouts or missing order data; it does not establish infinite cover.

If a merchant has 30 on hand, six committed and four unavailable, its available inventory is 20 in this fictional Shopify example. Ten incoming units do not become available until received and allocated to that state. If a quantity is stale, incomplete or belongs to an unrelated fulfillment location, flag it for review.

## What a review sheet should show

- The exact product variant and creative version, with an explicit unmapped or unknown state.
- Available quantity, as-of time and same-scope daily unit sales; distinguish zero from missing data.
- Catalog/feed refresh time, if relevant and authorized. An observed stock change does not prove ad delivery has changed.
- Spend and order metrics from the merchant's authorized reports, separately from public creative observations.

A low-cover observation prompts a merchant to review inventory, replenishment, catalog status and campaign settings. No universal threshold is implied. Do not automatically change campaign budgets from this sheet or claim stockouts caused a change in ad performance.

## Where TubeText fits

[Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) organizes supported, authorized creative material into hooks, offers, calls to action and visual/script descriptions. Review its [output schema](https://apify.com/tubetext/video-ad-analyzer/output-schema). [TikTok Shop Product Data API](https://apify.com/tubetext/tiktok-shop-product-scraper/output-schema) documents public product observations, including variant stock when available. Neither supplies authorized private POS, order history, allocation, safety stock, validated catalog sync or campaign budget controls.

Keep customer records and credentials private; use authorized sources only. Consult current product pricing before running any Actor. This is an invented static checklist, not a live ad, inventory, Actor or integration test.
