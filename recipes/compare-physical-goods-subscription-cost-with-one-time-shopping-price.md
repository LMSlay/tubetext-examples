# Compare a physical-goods subscription cost with a one-time shopping price

A recurring coffee delivery might appear with a zero price in a merchant feed, a lower introductory price on the product page, and a different amount when it renews. These three numbers describe different things. A price-monitoring report should not conclude that the product is free, or compare a first delivery discount against a competitor's normal recurring payment.

## Audit the offer before ranking it

1. Keep the observed product URL, offer identifier, exact pack size, target country, currency and observation time.
2. Classify the payment arrangement: standalone purchase, replenishment subscription, telecom contract, or financing. Do not merge them.
3. For an eligible physical-goods subscription, Google's documented Shopping rule is a US-targeted Shopping ad on Search, with specific permitted product categories. Check the current category and marketing route.
4. Preserve the feed's `price` and `subscription_cost` separately. For this feed type, the former is required to be zero but is not the displayed subscription charge.
5. Preserve the billing unit, count of required periods and regular payment amount. A payment every month is not a one-time cost.
6. Google's specification uses a period length of one for cancel-anytime offers. That does not represent cancellation after the first charge.
7. Keep a temporary intro price and regular charge in distinct columns. The subscription feed amount follows the regular, undiscounted payment; for scheduled increases the specification calls for the highest payment.
8. Separately record the actual stated introductory duration, later charges, cancellation terms and automatic renewal behavior.
9. Match the frequency and price to the correct product variant; never borrow a different pack's offer.
10. Note any mandatory fee and its inclusion in the quoted recurring amount. Avoid adding it twice.
11. For actual buyer cost, check shipping, tax and any one-off charges at the same destination. They may not be present in the public feed price.
12. Compare the same delivery quantities and elapsed horizon, with equivalent cancellation assumptions.
13. Preserve unknown future charges, unavailable checkout details and ambiguous quantities as unknown. Do not invent a lowest price, lifetime cost or savings.
14. Require the actual subscription terms and checkout rules before treating a public snapshot as a purchasing decision.

## Fictional comparison

Coffee, one 500 g bag each month. USD, no shipping/tax in this illustration, no extra fees, discounts applied exactly as shown, and exactly three monthly deliveries for the three-cycle comparison.

| Offer | Payment type | Feed price | First payment | Subsequent monthly payment | Required periods |
|---|---|---:|---:|---:|---:|
| A | Cancel-anytime subscription | $0 | $15 | $27 | 1 |
| B | Three-month subscription commitment | $0 | $23 | $23 | 3 |
| C | Individual purchase | $25 | $25 | $25 per separate purchase | None |

For the fictional A and B feed, subscription cost values are respectively `month:1:27 USD` and `month:3:23 USD`. C has no subscription cost.

| Check | Result |
|---|---:|
| A one delivery, if canceled in time | $15 |
| B minimum commitment | $69 |
| C one purchase | $25 |
| A three deliveries | $69 |
| B three deliveries | $69 |
| C three individual purchases | $75 |
| A three-delivery cost per 100 g | $4.60 |
| B three-delivery cost per 100 g | $4.60 |
| C three-delivery cost per 100 g | $5.00 |
| Actual post-horizon charges | Unknown without continuation/cancellation |

Assume another fixed subscription D asks for $18 for month one and $28 for months two and three; under a verified three-period agreement its expected pre-tax total is $74. A regular/highest-amount representation of `month:3:28 USD` must not be mistaken for a complete payment schedule ($84 would ignore the temporary lower price). Likewise a cancel-anytime offer's minimum commitment and its projected six-month expenditure are different quantities.

## Where public shopping data fits

Use authorized product snapshots to compare current public offers, variants and advertised prices. Reconcile the checkout and terms manually when pricing depends on recurring payments or customer conditions. [TubeText's existing tools](https://apify.com/tubetext) are not proof of access to private merchant feed attributes, a user's subscription account or private checkout. This is a static example; no live purchase, feed modification or Actor run was performed.

## Official references (checked 2027-01-01)

- [Google Merchant Center: subscription_cost](https://support.google.com/merchants/answer/7437904)
- [Google Merchant Center: recurring billing policy](https://support.google.com/merchants/answer/6150006)
