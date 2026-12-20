# Compare public prices without mixing in member-only offers

A low number is not always a price the same buyer can get. [Google Merchant Center](https://support.google.com/merchants/answer/12922446?hl=en) distinguishes ordinary and sale prices from loyalty benefits; the latter may also change the shipping charge. Use those as separate evidence categories, not interchangeable amounts.

## Before flagging a competitor price drop

- Match the exact variant, units, seller, market, currency, delivery region and observation window. Record the displayed item price and shipping separately.
- Mark each offer as public, eligible only under a named condition, or unknown. A membership tier, first-order coupon or multibuy is a condition even when the price is publicly visible.
- Compare like with like. Only add shipping when the amount and destination basis are known. If seller checkout is required to settle the price, mark the public total unverified; don't call it buyable merely because a listing is visible.
- For a merchant's own repricing decision, check its authorized inventory separately. Public competitor availability is not an inventory count.

| Fictional observation | Result |
| --- | --- |
| Yesterday public €100 + €5 shipping. Today public €100 + €5, and members pay €90 + €0. | Public total unchanged at €105; keep a €90 conditional observation. |
| “€8 each” only when buying three; one unit remains €10. | Record package cost and minimum quantity. No single-unit price drop. |
| Today the public listing shows €98, but shipping depends on an unchecked postcode. | Item price fell €2; delivered price change unknown. |

[TubeText Idealo](https://apify.com/tubetext/idealo-price-scraper) documents public per-market summaries and shop-offer rows with displayed price and a shipping-inclusive total when available. Check the underlying offer before assigning eligibility or confirming checkout. This worksheet does not assert that the Actor labels loyalty tiers or verifies personalized shipping, and was not produced by an Actor run.
