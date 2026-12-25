# Audit marketplace cart offers that cannot be added together

A product card can display a promotional price without establishing that the same discount is available on every selected item in a basket. When estimating the cost of a planned purchase, distinguish the displayed offer, its restrictions, and the actual order-level calculation.

## Observed demand

In a [December 2026 AliExpress discussion](https://www.reddit.com/r/Aliexpress/comments/1yn7f7c/price_changes_when_added_to_cart/), a shopper reported a price increase after adding a product to a cart. They later reported seeing the lower amount again after changing the cart selection. Other commenters speculated that a one-use promotion could shift between items. The exact campaign conditions and paid amount were not established; this is not evidence of a universal selection-order rule.

AliExpress's [general bonus terms](https://terms.alicdn.com/legal-agreement/terms/c_end_product_protocol/20231025193706425/20231025193706425.html) describe additional campaign-specific terms, qualifying conditions, product and regional restrictions, and expiry. Review the terms of the actual promotion rather than assuming multiple displayed offers can be combined. Do not seek to obtain a limited-use benefit more times than permitted.

## Evidence fields for a permitted purchase or an authorized dataset

- Product/variant, seller, quantity, currency, destination, observation time.
- Price observed on the listing, any specified account/campaign eligibility, and whether the displayed amount is a promotional quote.
- Actual intended selected basket and its order- or item-level discount amounts, shipping, tax/fee basis and payment total. Use only your own authorized order information or licensed merchant records.
- Eligibility and validity window, including unknown or conflicting conditions. Keep a failed or replaced discount separate from a genuine price change.
- Actual order and payment records, only where authorized, if you need realized cost rather than an estimate.

A publicly displayed price by itself is not proof of inventory for a chosen variant, a returning-customer price, or a final order amount. Do not add individually advertised deductions unless the order breakdown confirms they apply together.

## Fictional arithmetic

Suppose two items have ordinary prices of $10 and $12, and each independently advertises a $4 reduction. These are fictional amounts, not a live marketplace campaign.

| Scenario | Merchandise subtotal | Delivery | Total before other taxes |
|---|---:|---:|---:|
| No promotion is available | $22 | $3 | $25 |
| Only one $4 order-level reduction is eligible | $18 | $3 | $21 |
| Both $4 reductions actually permitted | $14 | $3 | $17 |

Simply adding the two lower advertised product prices underestimates the one-reduction scenario by $4 even though delivery is identical. With two units of each item but the *same hypothetical single* $4 reduction, the merchandise subtotal is $40, rather than assuming another discount for every unit. Only a validated checkout breakdown can establish the actual payable amount. No scenario here establishes eligibility.

## Applying data cautiously

The existing [TubeText AliExpress search output schema](https://apify.com/tubetext/aliexpress-search-scraper/output-schema) documents a displayed price, currency, optional badges and `priceIsNewShopperDeal`; its [input description](https://apify.com/tubetext/aliexpress-search-scraper/input-schema) documents `skipNewShopperDeals` for filtering rows. The flag only describes the documented type of new-shopper label, and unmarked or excluded rows do not establish that a price is attainable or free of other promotion conditions. The schema does not return private cart allocation, verified SKU-level order prices or final payment data. 

AliExpress's [Terms of Use, section 3.2(a)](https://terms.alicdn.com/legal-agreement/terms/suit_bu1_aliexpress/suit_bu1_aliexpress202204182115_66077.html) restrict systematic collection and commercial exploitation without permission. Use seller-owned exports, explicitly authorized APIs or licensed datasets for commercial analysis; do not assume a public listing or documentation grants collection or republication rights. This guide is about interpreting authorized records, not automating a shopping cart, circumventing restrictions, or obtaining unintended discounts.

Eight synthetic subtotal, quantity, discount and delivery checks were performed on the fictional example. No live cart, Actor, purchase, or payment was used.
