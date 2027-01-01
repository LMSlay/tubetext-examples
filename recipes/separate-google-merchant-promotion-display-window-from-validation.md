# Separate Google Merchant promotion display dates from validation dates

A public Shopping offer can show its ordinary price before a coupon is advertised, even when a merchant has already made that coupon testable on its website. A price monitor should not confuse the review period, the scheduled display period and an observed redemption.

## Three clocks, three different meanings

For a merchant using a promotions data source, Google documents two separate attributes:

- `promotion_effective_dates`: the period during which the offer is available for testing.
- `promotion_display_dates`: the optional period for public display on Google. If absent, the effective dates determine the display schedule. Early validation is possible by starting the effective window earlier and keeping the end times aligned. Approval is still required.

See [Google's promotions formatting FAQ](https://support.google.com/merchants/answer/13507032?hl=en) and [display-date specification](https://support.google.com/merchants/answer/13861050). This separate scheduling technique applies to uploaded promotions data sources; do not assume the same controls are available in Promotion Builder. A product-level [sale price](https://support.google.com/merchants/answer/6324471) is a different attribute and should not be replaced with a checkout-code price.

## Worked example

Suppose an invented store sells headphones for $80, with a $15 coupon for one eligible item. Before tax and shipping, the conditional price is $65. The store wants Google to advertise the offer from January 5 at 09:00 EST through January 6 at 18:00 EST. It makes the coupon testable a day earlier.

| Schedule | Local EST | UTC |
| --- | --- | --- |
| Validation starts | Jan 4, 09:00 | Jan 4, 14:00 |
| Public display starts | Jan 5, 09:00 | Jan 5, 14:00 |
| Both end | Jan 6, 18:00 | Jan 6, 23:00 |

The effective window is 57 hours; the scheduled display window is 33 hours, with 24 hours allocated before display. In ISO date-range form, for example:

```text
effective: 2027-01-04T09:00:00-0500/2027-01-06T18:00:00-0500
display:   2027-01-05T09:00:00-0500/2027-01-06T18:00:00-0500
```

Here are the expected scheduling states using half-open intervals for the fictional audit. These are not actual Google serving timestamps.

| Observation time (UTC) | Effective? | Scheduled display if approved? | What to record |
| --- | --- | --- | --- |
| Jan 4, 15:00 | Yes | No | $80 listed; promotion not yet scheduled for public display |
| Jan 5, 14:00 | Yes | Yes | $80 listed, $15 conditional coupon if visible; verify eligibility |
| Jan 6, 23:00 | No | No | $80 listed; expired promotion is not an available discount |

If the display field were omitted, the Jan 4 observation would already be inside the intended display window, subject to approval and serving. Conversely, if Google's approval is still pending on Jan 5, being inside a display window does not prove the offer is live.

## Compare actual offers, not planned savings

Suppose a shopper is eligible, and the $15 code really works at checkout on January 5. Record $80 as the observed listing price and $65 as the verified pre-tax, pre-shipping discounted total. If the same code fails or eligibility is unknown, do not replace $80 with $65. A competitor offering an unconditional $70 might be cheaper for that shopper. A separate $100 variant would cost $85 under the same coupon only if it is eligible; do not transfer eligibility between variants by title.

Save merchant, exact item/variant, currency, market, observation time, listed price, the observed coupon terms, and verified checkout amount when legitimately available. For a seller's own feed, additionally record the promotion ID, validation and display schedules, review state and item mapping. A competitor snapshot cannot read a private promotion source. For a real expired promotion, consult [Google's expired promotion guidance](https://support.google.com/merchants/answer/14783588); do not silently extend an old observation.

[TubeText's idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper) provides starting public offer evidence in supported markets, not Google Merchant Center private promotion schedules, approval or guaranteed redemption. This guide is a static illustrative reconciliation of dates and prices (15 arithmetic assertions); no live Actor, merchant account, feed or checkout was run.
