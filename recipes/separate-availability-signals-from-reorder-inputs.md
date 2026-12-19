# Separate availability signals from reorder inputs

A competitor running out of stock can be useful context. It does not tell you how many units you have, how quickly you will sell them, or when your supplier will deliver. Keep those inputs separate so one public observation cannot silently turn into a purchase recommendation.

## Run an internal check first

For each exact variant, compare sellable inventory, reserved units if they are not already deducted, recent demand during in-stock periods, and confirmed inbound quantities and dates. Keep supplier minimums and lead times separate from estimated arrival dates. If lead time or own inventory is missing, return a review flag instead of a reorder number.

| Synthetic observations | Decision |
| --- | --- |
| Own sellable stock is 30, demand is 10/day, and the supplier confirms incoming stock in five days. | Flag a projected two-day gap before inbound, not an exact purchase quantity. |
| Rival stock drops to zero while own sellable inventory and confirmed inbound have not changed. | Record a market signal. Do not change the order quantity from that observation alone. |
| Another color was out of stock while pink sold twice as fast as usual. | Mark potential substitution. Do not automatically use pink's temporary sales rate as baseline demand. |
| The competitor row disappeared after a failed fetch. | Mark it unknown; do not issue an out-of-stock alert. |
| A purchase order exists without a confirmed date. | Show the inbound separately; do not assume it arrives before depletion. |

If [TubeText's public TikTok Shop stock snapshot example](https://apify.com/tubetext/tiktok-shop-product-scraper/examples/tiktok-shop-sales-stock-tracker) fits your market research, keep those rows in a separate evidence table keyed by public shop and product identity. It is not a source for your ERP stock, lead times or purchase orders and does not produce reorder recommendations.

[SpecialKids' founder describes variant demand substitution and supplier lead times](https://www.inventory-planner.com/customer-stories/specialkids-slashes-stockouts-by-77-with-inventory-planners-perfect-fit-solution/) in a vendor-hosted interview. Results are not independently verified; all rows above are synthetic and no live inventory or Actor was run.
