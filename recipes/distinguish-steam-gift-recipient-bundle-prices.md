# Steam gift bundles: separate the purchaser's displayed price from the recipient's quote

A publisher investigating feedback about surprising gift prices should separate the game the buyer intended to send, any bundle selected, and the account the gift is for. A public store price is not a receipt, and a purchaser's existing library does not necessarily determine a friend's price.

## Which bundle is involved?

Steamworks [bundle documentation](https://partner.steamgames.com/doc/store/application/bundles) describes two modes:

- **Complete The Set:** the missing items are the ones purchased at the bundle discount. For a gift, ownership in the recipient's library determines that set.
- **Must Purchase Together:** the bundle has an all-items eligibility condition; gifting is supported, but do not apply the missing-items formula to this mode.

Individual package prices, discount, regional availability, currency and the actual checkout can vary. A report that adding a wishlist item selected a bundle is a user observation to reproduce, not a universal storefront rule.

## Fictional comparison

Game A costs $12 and Game B costs $8, with a 25% complete-the-set discount in the same region and currency. The payer owns A. Assume the bundle is otherwise eligible and no taxes or other adjustments.

| Intended action | Relevant ownership | Included items | Illustrative price |
|---|---|---|---:|
| Buy for self | Payer owns A | B | $6 |
| Gift bundle | Recipient owns neither | A and B | $15 |
| Gift bundle | Recipient owns A | B | $6 |
| Gift just B separately | Recipient eligible for standalone B | B | $8 |
| Gift bundle | Recipient ownership unknown | Unknown | Unknown |

The hypothetical $15 gift price is $9 above the payer's $6 personal bundle estimate. It is also $7 more than the standalone B example, because the included items differ. That is neither evidence of overcharging nor a prediction of the live quote. If the intended purchase is B only, check the selected product/package, recipient and final item breakdown before payment. A purchaser with both products would have no missing items for their own complete-the-set purchase; don't turn the empty set into a $0 free gift. Record ineligibility separately from an unknown price.

## Reviewing user feedback as a product team

Keep the reported price, observation time, storefront region, intended gift, chosen bundle type, and actual final item list separate. If authorized order/support records are available, compare the receipt to the cart shown before checkout. Only the platform can confirm acceptance, entitlements and any refund; do not infer those outcomes from a review.

The [TubeText Steam Reviews output](https://apify.com/tubetext/steam-reviews-scraper/output-schema) supports game identity through `gameId`, review text, optional current US price `priceUsd`, and review attributes `steamPurchase` and `receivedForFree`. Those attributes don't reveal a different recipient's library or a transaction's actual price. The schema does not provide private carts, gift-recipient ownership, personalized bundle quote, bundle contents, or refund records. It can organize permitted public feedback samples for triage; it cannot place or verify a purchase. Consult [current pricing](https://apify.com/tubetext/steam-reviews-scraper/pricing) before any run.

This is a static example, not a live checkout or Actor run. Official Steamworks documentation checked December 25, 2026.
