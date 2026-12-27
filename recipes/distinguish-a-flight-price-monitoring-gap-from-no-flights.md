# Distinguish flight-price monitoring gaps from searches with no flights

A price monitor should not treat a failed search as a cheap fare, a sold-out route or an observed price change. A historic [Vesta issue](https://github.com/elyxlz/vesta/issues/822) documented a flight-search command returning empty arrays on every tested route while reporting successful execution. Its [merged repair](https://github.com/elyxlz/vesta/pull/1019) addressed the underlying dependency. That was a different project's reported failure, not a verified problem with TubeText.

## Keep the expected search manifest

Before each scheduled pull, record the intended route, travel dates, round-trip or one-way scope, passenger count, cabin, stops, currency and observation time. Give each search a stable key. The dataset is evidence of what was returned, not necessarily a record of every expected search.

The [TubeText Google Flights output schema](https://apify.com/tubetext/google-flights-scraper/output-schema) describes the statuses `ok`, `no_flights` and `error`; it distinguishes flight, summary and calendar-day rows. It also documents the total passenger price, currency and an optional error reason. A missing expected row cannot be turned into `no_flights` by default.

* Accept a price observation only where the appropriate result type, search scope, currency and numeric price agree. A summary or calendar result does not give a flight-by-flight offer.
* Preserve explicit `no_flights` as a source observation for that precise search, not proof that the route is sold out. Preserve `error` separately. Keep absent manifest rows as unobserved.
* Do not overwrite the previous valid price with zero or with a missing value masquerading as a price. Mark the older price stale and retain its original timestamp. Only compare two valid, comparable observations.
* If several previously healthy routes and a regularly checked control all return empty unexpectedly, investigate the source or integration. A healthy control is not proof that another route was fetched correctly. Verify via an allowed source or documented interface rather than inferring availability from an execution status.

## Fictional monitoring fixture

All examples refer to separately authorized searches, one passenger, identical fare scope in USD, at 09:00 yesterday and 09:00 today. Prices and routes are invented.

| Search | Last valid fare | Today's result | Price monitor decision |
| --- | ---: | --- | --- |
| A | 240 | Matching flight, `ok`, 210 USD | Valid change −30 USD |
| B | 180 | Explicit `no_flights` | No price observed; keep old price stale |
| C | 300 | `error`, parse failure | Retrieval failed; keep old price stale |
| D | 150 | No row for expected search | Unobserved; keep old price stale |
| E | 200 | `ok`, missing price | Invalid observation; investigate |
| F | 220 | `ok`, 205 EUR | Not comparable to the USD series |
| Control | 410 | Matching flight, `ok`, 415 USD | Valid control change +5 USD |

Only two current prices can be compared with their prior snapshots. A $25-decrease alert fires for A alone; B through F are not declines, and they must not disappear from the monitoring summary. The old values are retained with yesterday's timestamp, not represented as current offers. If the control fails next time, treat it as an investigation signal, not an automatic declaration that every no-flight result was an error.

[TubeText Google Flights](https://apify.com/tubetext/google-flights-scraper) supplies observed prices, not guaranteed inventory, ticketing or booking. Its pricing page governs usage fees, including applicable starts and result events; a failed or empty observation must not be assumed free. This is a static decision example, not a live query, outage test or measured reliability claim. TubeText Labs maintains the linked Actor.
