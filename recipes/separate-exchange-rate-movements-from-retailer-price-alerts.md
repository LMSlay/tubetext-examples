# Separate exchange-rate movements from retailer price alerts

When you compare prices across countries in a reporting currency, a lower converted number is not necessarily a discount by the retailer. Keep the source-currency observation and the conversion alongside each other. For example, the shop can leave a price at GBP 100 while its EUR equivalent falls.

[One self-hosted price tracker](https://github.com/devoidx/price-tracker) documents daily currency conversion, historical charts and price alerts. Those are useful workflow requirements, not evidence of any problem in that project or of a request to buy a data service.

## Store two separate observations

Use the [TubeText idealo scraper](https://apify.com/tubetext/idealo-price-scraper) for public product-market and offer snapshots. Its documented offer fields include `market`, `shopName`, `offerTitle`, `price`, `shippingCost`, `totalPriceWithShipping` and `currency`. Keep the product ID, stable offer identity where verified, condition, market, delivery context and your own capture timestamp alongside each record. Do not assume an identical product title identifies the same retailer offer.

For each comparable price, attach a separate FX record with the rate source, effective date, retrieval timestamp, numerator and denominator. For instance, if the rate is GBP per EUR, divide the GBP amount by that rate to obtain a EUR estimate. The [ECB reference rates](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.eu.html) are normally published on working days, excluding TARGET closing days, and are reference data, not payment rates. A weekend capture may use an older published rate; keep that date visible and enforce a chosen maximum age. Do not look ahead to a rate that was not available at capture time.

For a verified comparable offer and one reporting currency, write `P0` and `P1` for its two prices in the same local currency; `R0` and `R1` for units of reporting currency per one local unit:

- Actual observed retailer change: `P1 - P0` in the local currency.
- Retailer-change contribution to reporting-currency change at the old rate: `(P1 - P0) * R0`.
- FX contribution applied to the new amount: `P1 * (R1 - R0)`.
- Their sum is exactly `P1 * R1 - P0 * R0` before rounding. This is one defined attribution convention; use it consistently.

Keep item-price and shipping-inclusive-total alerts separate. If shipping is unknown, a known item-price change can still be reported, but a total-cost change cannot. A different seller, variant, or delivery context requires a fresh baseline; a failed check is not a price. See [offer turnover](tell-idealo-price-cuts-from-offer-turnover.md) and [cross-market variant identity](idealo-compare-exact-variant-across-markets.md).

## Fictional examples (rates in EUR per GBP)

| Previous item price / rate | Current item price / rate | Local observation | EUR estimate |
| --- | --- | --- | --- |
| GBP 100 / 1.20 | GBP 100 / 1.10 | Unchanged | 120 to 110; FX only |
| GBP 100 / 1.20 | GBP 90 / 1.20 | Down GBP 10 | 120 to 108; retailer only |
| GBP 100 / 1.20 | GBP 90 / 1.30 | Down GBP 10 | 120 to 117; retailer -12, FX +9 |
| GBP 100 / 1.20 | GBP 105 / 1.10 | Up GBP 5 | 120 to 115.50; FX offsets increase |
| GBP 100 / 1.20 | GBP 90 / no usable rate | Down GBP 10 | Unknown; no converted alert |
| GBP 100 / 1.20 | Different offer GBP 80 / 1.10 | Not comparable | No same-offer change |

A buyer can choose a converted-price threshold alert even when the retailer changed nothing. Label it as such. For a retailer-price-drop alert, use the local-currency movement only. Round display amounts after calculations and retain the full-precision inputs. Do not overwrite an earlier observation by reconverting it with today's rate.

This is a static reconciliation example using fictional prices and rates, not a live run, payment quote or automatic alert feature of TubeText. Exchange rate spreads, tax, duties, delivery eligibility and card fees can change the actual checkout amount. The public actor does not establish those private settlement details. Check the [current pricing tab](https://apify.com/tubetext/idealo-price-scraper/pricing) before running; a product-market observation can be billable. 
