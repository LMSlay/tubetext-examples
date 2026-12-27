# Diagnose a missing airline in a flight quote API

If you are evaluating a flight price API for routes served by a regional carrier, do not equate the number of returned rows with airline coverage. A missing carrier, an unpriced source itinerary, a result cap and an unavailable quote are different observations.

## Fix the comparison scope

Pick a few representative routes for which the airline itself displays a relevant, priced itinerary. Record the exact airport pair, departure date, one-way or round-trip scope, number and kind of travelers, cabin, stops, currency, flight numbers, local times, and observation time. Do not mix fares for different itineraries or cabins. Collect the public reference at a comparable time and compare the corresponding result, not just the airline's name.

Google explains in its [flight-search help](https://support.google.com/travel/answer/2475306?hl=en-EN) that not every airline or option is included. Its [ranking help](https://support.google.com/travel/answer/7664728?hl=EN) also distinguishes the ordering of priced and unpriced itineraries, and the Best and Cheapest result views. The presence or absence of a public result does not establish total airline inventory.

In [TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper), fix the same `routes`, `departureDate`, `adults`, `cabin`, `maxStops` and `currency` using the documented [input fields](https://apify.com/tubetext/google-flights-scraper/input-schema). For this audit use a one-way route and keep `calendarDays` at zero. The documented `maxFlightsPerSearch` is 1–100, default 30; the order starts with Google's Best flights. A larger cap permits more rows, not a promise of additional source coverage.

## Five fictional observations

These examples represent five separate matched-scope checks, not actual flights, fares or Actor runs. Assume the small cap is 2 and the expanded cap is 5; compare both observations to the same source snapshot as closely as possible.

| Case | Airline direct | Google public search | API with cap 2 | API with cap 5 | Audit status |
|---|---|---|---|---|---|
| A | Has priced itinerary | Priced, third position in comparable Best order | Missing | Present | Recovered at larger cap |
| B | Has priced itinerary | Itinerary visible, no fare shown | Missing | Missing | Source has no visible price |
| C | Has priced itinerary | Not observed under matched filters | Missing | Missing | Possible source-scope gap |
| D | Direct site unavailable | Source check unavailable | Missing | Missing | Unknown, not evidence of no flight |
| E | Has priced itinerary | Priced, first position in comparable Best order | Missing | Missing | Unresolved extraction discrepancy |

For A, the expanded result is useful evidence that output limits matter in this sample. If observations were made at different times, changing source results may also explain the difference. Never extrapolate from A to complete coverage. For B, keep the unpriced source observation separate from priced quotes. For C, inspect the carrier's public distribution scope and confirm all the filters; the API cannot establish whether Google held an undisclosed quote. D remains unknown. For E, preserve the input, source evidence, UTC time, and actual result status for an authorized follow-up. Do not label the cause a parser defect without reproduction.

## Reconcile row identity and success

The [output schema](https://apify.com/tubetext/google-flights-scraper/output-schema) lists `type`, `status` (`ok`, `no_flights`, `error`), route, price, currency, airlines, flight numbers, stops and legs, as well as a Google Flights URL where available. Keep summaries separate from individual flight rows. Use the leg detail to compare itinerary identity. A shared carrier name, route or airport alone is insufficient; compare marketing and operating information manually if it matters and is not present in the output.

One successful search for a carrier never proves full coverage, and one absent row is not proof of a sold-out flight. Record actual charged result events and start fees if you later make an authorized run, rather than pricing a run from guessed output size. This checklist is a static example, not a live test, a statement of booking availability, a price guarantee, or a recommendation to purchase tickets.
