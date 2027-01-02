# Check the eligible Buy X get Y subtotal, not the whole Shopify cart

A promotion can fail even when the basket total exceeds its advertised spending threshold. Shopify's native Buy X get Y discount has its own qualifying subtotal. In particular, an eligible item already receiving a combinable product discount can be excluded completely from that subtotal, rather than counting at its reduced price.

## Invented basket

Assume a native promotion grants one €20 accessory at no charge when eligible one-time purchases total at least €100. The customer has added the accessory separately and the promotion otherwise applies. Items A and B belong to the qualifying collection; the accessory and item C do not.

| Item | Current merchandise price | Counts toward threshold? |
|---|---:|---|
| A | €60 | yes |
| B | €45 | yes, if not already product-discounted |
| C | €30 | no |
| Accessory | €20 | no |

Example A: no other discounts. Eligible spend is €60 + €45 = €105. The cart contains €155 of merchandise before the promotion; after the €20 gift reduction, it is €135 before any applicable shipping/tax.

Example B: B already has a combinable €5 product discount applied. The €40 remaining on B is not part of the threshold calculation. Eligible spend is €60, not €100. The gift is not earned under this scenario. The merchandise subtotal is €150, not €130.

Example C: keep B's discount and add another undiscounted qualifying product costing €40. Eligible spend becomes €100. Merchandise before the gift reduction is €190; after the gift reduction it is €170. Paying part of this total with store credit does not change eligibility.

These examples assume the indicated product discount is actually applied and remains combined. They are not a prediction of Shopify's discount selection when multiple offers compete. Taxes and shipping do not contribute to the threshold, and a qualifying purchased gift card is different from a gift card used as payment.

## How to compare the offer

1. Record the exact product variants, currency, quantities, collection membership, purchase type and observation time.
2. Distinguish eligible Customer buys items from reward items and other merchandise. Track existing product-level discount allocations separately.
3. Check the actual promotion combination and the eligible spend at checkout, not just a banner or gross cart amount. For a code, confirm it is valid; for an automatic offer, check it actually appears. The reward item must be in the cart.
4. Store the ordinary product price as a separate observation; do not replace it with a basket-conditioned "free gift" effective price. Do not claim a verified saving when the cart has not been checked.
5. If exact eligibility is unknown, keep that offer conditional.

[TubeText's idealo Price API](https://apify.com/tubetext/idealo-price-scraper) can record public price and shipping observations for supported European markets. It cannot verify an individual Shopify checkout, collections configured for a private discount, discount combinations, or a customer's payment eligibility.

Reference: [Shopify Help Center: Buy X get Y discounts and purchase requirements](https://help.shopify.com/en/manual/discounts/discount-types/buy-x-get-y).

All euro amounts are fictional, with static arithmetic only; no real cart, order or Actor run.
