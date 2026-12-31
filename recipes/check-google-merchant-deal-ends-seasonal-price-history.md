# Check Google Shopping Deal Ends eligibility against seasonal price history

A product can be genuinely discounted without qualifying for a countdown badge. When monitoring prices, keep the public price, temporary sale, and the separate Deal Ends annotation distinct.

## Use the correct rule for the season and surface

[Google Merchant Center's Deal Ends guidance](https://support.google.com/merchants/answer/17371375?gl=US&hl=en) describes countdown annotations on Shopping ads, with geographic exclusions (EEA+, India, Switzerland and the UK). The holiday window is October 15 through January 5; outside it Google uses another set of requirements.

| Deal Ends requirement | Holiday period | Other periods |
|---|---:|---:|
| Minimum reduction from post-deal price | 10% | 5% |
| Lowest effective item price lookback | 60 days | 15 days |
| Maximum time left to scheduled expiry | 7 days | 7 days |
| Minimum interval between Deal Ends on the same offer | 60 days | 15 days |

For non-holiday promotions, Google specifies actual price discounts rather than unrelated benefits. For sale-price inputs, the documentation calls for the price and effective-date attributes. It also describes combined sale and promotion prices. Record the actual final eligible price, rather than adding discount percentages or assuming all promotions stack. Consult the current rules, especially around the season boundary.

The [ordinary sale-price annotation requirements](https://support.google.com/merchants/answer/9017019?hl=en) are distinct and depend on destination and placement. A sale badge or a crossed-out price is not evidence that the countdown criteria are satisfied.

## Synthetic offer-level checks

Assume a supported US Shopping ads target, valid sale-price and date data, one $100 post-deal price, a genuine price-affecting sale, and reliable own-offer effective-price history. Each row is an independent hypothetical offer checked on the specified day; the historical minimum is for the applicable prior lookback, and interval is since the last Deal Ends for that offer.

| Check date | Effective sale price | Prior min | Interval | Days left | Numerical checks |
|---|---:|---:|---:|---:|---|
| Dec 29 | $90 | $92 | 65d | 4d | Pass |
| Dec 29 | $90 | $85 | 65d | 4d | Fails historical price |
| Dec 29 | $90 | $92 | 59d | 4d | Fails interval |
| Dec 29 | $91 | $92 | 65d | 4d | Fails 10% discount |
| Jan 10 | $95 | $96 | 16d | 4d | Pass |
| Jan 10 | $95 | $96 | 16d | 8d | Fails expiry |
| Jan 10 | $95 | unknown | 16d | 4d | Insufficient evidence |

Here $90 against $100 is an exact 10% reduction; $95 is 5%. These inclusive minimums are for Deal Ends, not the separate ordinary sale badge. The Jan 10 example uses a 15-day historical check and interval; do not copy holiday thresholds into it. The model doesn't assume a midnight timezone for the boundary; use the actual effective-date and applicable reporting timezone.

A pass in this worksheet indicates that the illustrated numerical tests pass. It is not a guarantee of the platform's rendering or of advertising performance. Google can decide which annotations to display. An observed sale alone doesn't establish full eligible history.

## Maintain a usable price history

- Keep market, offer identifier, merchant, exact variant and unit quantity, currency, capture time, active base/sale prices, effective promotion conditions and true expiration separately.
- Distinguish confirmed own-offer history from sampled public observations. A missing day isn't a zero-priced day; a visible minimum from sparse observations is not proof of the actual minimum.
- Keep prior Deal Ends interval evidence for the particular offer and actual channel. Do not infer it from ordinary sale history.
- Avoid treating an annotation as a new customer, completed purchase or contribution-margin improvement. Compare final checkout price with actual landed cost and fees for the merchant's decision.
- When only monitoring competitors, record the observed price and visible badges without claiming access to private feeds or exact eligibility.

[TubeText idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper) documents public offer snapshots for DE, AT, FR, IT, ES and UK. Those markets do not cover the US example above, and the snapshots cannot establish a merchant's private Google price history or countdown eligibility. They are useful for a separate public price-monitoring comparison, not a Deal Ends eligibility feed. This is a static worked example, not a Merchant Center feed modification or Actor run.

Sources: [Deal Ends annotation](https://support.google.com/merchants/answer/17371375?gl=US&hl=en), [sale price annotations](https://support.google.com/merchants/answer/9017019?hl=en), [sale_price attribute](https://support.google.com/merchants/answer/6324471).
