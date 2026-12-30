# Compare a Delta Companion Certificate with a two-passenger cash fare

A companion certificate may be useful, but a lower public fare is not automatically an eligible primary fare. Compare the available certificate checkout and normal two-person quote at the same route, dates and cabin before deciding whether the benefit actually saves money.

## Verify eligibility first

[Delta's current Companion Certificate terms](https://www.delta.com/us/en/booking-information/companion-certificates) distinguish Platinum and Reserve certificates, list eligible origins and destinations, and restrict the eligible fare classes. For a Platinum certificate, Delta Main inventory must be in one of the specified classes (L/U/T/X/V), not Delta Main Basic. Reserve has additional cabin-specific rules. A general seat search may show flights without certificate inventory.

The terms require the travelers to share a reservation, and travel must finish by the certificate's expiry. Check the certificate in the actual owner's redemption session: routing, carrier, advance-purchase and stay restrictions, allowed payment methods, and the exact bookable fare. The current US terms cap the companion's government taxes and fees at $80 for a qualifying domestic round trip of up to four flights; this is a cap, not a flat fee or a guarantee that a specific trip qualifies. Other costs may apply.

## Fictional matched quotes

Assume a two-adult, four-night US domestic round trip in Delta Main, same dates and comparable fare conditions. Both passengers are traveling before the certificate expires. The following are invented totals in USD; no availability was checked.

| Candidate | Ordinary cash quote for two | Eligible primary ticket total | Companion taxes and fees | Combined certificate checkout |
|---|---:|---:|---:|---:|
| Flight A | $520 | $480 | $60 | $540 |
| Flight B | $680 | $390 | $60 | $450 |

For A, using the certificate would cost $20 more than the public two-passenger quote. A calculation of $260 plus $60 = $320 would falsely suggest savings because it replaces the eligible primary fare with half the public price. For B, the certificate checkout is $230 below ordinary cash.

If an eligible certificate is already held, the immediate comparison is the total cash outlay, with any differing bags, seats and changes included. A certificate is also a limited benefit: if the same certificate could save more on another feasible trip, consider that alternative use. If evaluating a new card, assess its annual fee and all other benefits separately; the fictional checkout figures do not establish card profitability.

## Workflow for a fare shortlist

- Search ordinary cash prices for the full party with consistent dates, currency, cabin, market and trip structure. Preserve the time and price scope.
- Keep a separate, authorized redemption quote for each candidate; label missing eligibility or certificate inventory as **unknown**, not zero.
- Compare actual ticket totals and conditions in each checkout, not a scraped per-person label or the advertised maximum tax.
- Check cancellation and change conditions before issuance. Under Delta's current terms a cancellation can affect both tickets, and a fully unused certificate may return with its original expiry rather than a new validity period. Verify the applicable certificate and reservation terms.
- Never treat a previously issued ticket as eligible for a certificate discount simply because a new fare is available.

[TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper) describes public flight prices and date comparisons; its [API schema](https://apify.com/tubetext/google-flights-scraper/api/openapi) specifies party-level prices. It can provide a cash-fare shortlist where permitted. It does not read your Delta wallet, validate restricted certificate availability, apply certificates, or issue tickets. The example is static and uses fictional quotes; no account, API run, redemption or booking was tested.
