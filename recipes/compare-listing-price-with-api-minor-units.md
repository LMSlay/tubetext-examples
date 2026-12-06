# Compare a listing price with an API amount in minor units

A sheet says `GBP 79.95`; a payment export says `gbp, 7995`. Those can be the same amount, not a 100× price change. But an unlabelled `7995` cannot tell you that by itself.

## Normalize the field, not just the currency

- Keep the raw value, source, source field, currency and documented unit. A displayed decimal price is usually expressed in the major unit; verify the API contract separately.
- Convert with exact decimal arithmetic using the scale for that specific field. Some APIs distinguish payment and payout rules for the same currency. Flag unsupported or ambiguous fields instead of guessing a scale.
- After conversion, compare the same merchant, variant, quantity, market and price basis. A charge can include shipping, taxes or discounts; a listing item price might not. A payout or converted settlement amount is not the original charge.

## Worked example (synthetic)

| Source | Raw amount | Normalized value | What it means |
| --- | ---: | ---: | --- |
| UK offer, item price | £79.95 | GBP 79.95 | One item before shipping |
| Payment amount, documented minor units | `7995 gbp` | GBP 79.95 | Numerically equal; check order details before treating it as the same offer |
| Same offer, total including shipping | £84.95 | GBP 84.95 | Different price basis; use this when the charge includes £5 shipping |
| Payment amount, documented zero-decimal JPY | `7995 jpy` | JPY 7,995 | Do not divide by 100, and do not compare directly with GBP |
| Spreadsheet of unknown origin | `7995` | Unknown | Missing currency or scale; keep for review |

[Stripe's amount documentation](https://docs.stripe.com/currencies#minor-units) gives two-decimal and zero-decimal examples and lists special cases. It does not document the conventions of other platforms.

Maintained by the author of the [TubeText idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper). The Actor documents item price and total including shipping in shop offer rows. It does not verify payment records, merchant checkout or bank settlement. This is a static example; no Actor was run and no payment was made.
