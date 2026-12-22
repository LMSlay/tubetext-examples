# Filter long flight layovers without implying time outside the airport

For some trips, the traveler wants a longer connection on purpose: a chance to see another city rather than the shortest possible journey. A [December 2026 traveler discussion](https://www.reddit.com/r/Shoestring/comments/1yn277k/best_service_for_long_layovers/) describes looking for 10–14 hour connections and finding that a longer option actually cost more than a nonstop flight.

## Filter only the observed itinerary rows

[TubeText Google Flights API](https://apify.com/tubetext/google-flights-scraper) documents fare snapshots, stops, layover airport and duration data, and individual flight legs. Its [public input schema](https://apify.com/tubetext/google-flights-scraper/input-schema) provides a maximum stops filter and a result cap, not a dedicated layover-duration range. Its [output schema](https://apify.com/tubetext/google-flights-scraper/output-schema) distinguishes flight rows, summaries and calendar days.

For a specific route and date:

1. Keep complete priced flight rows with the same passenger, cabin, currency and fare scope. Use their individual layover durations, not the total journey time or the sum of separate short connections.
2. For a 10–14 hour preference, shortlist itineraries with at least one connection lasting 600–840 minutes inclusive. Keep missing connection details as unknown. Report how many complete itinerary rows were examined and how many matched.
3. Retain the actual connecting airport, local arrival and onward departure date/time, and whether an airport change is required. Inspect the source itinerary if any detail is unclear. Time windows should be checked in the connecting city's local time.
4. Compare the cost of the long-connection option against a comparable nonstop fare from the same search context. Show the fare difference, not a promise that a long connection saves money.
5. Google-selected results are capped. If nothing returned meets the preference, the right conclusion is “no matching connection in this retrieved sample,” not that no flight exists. Services such as [SerpApi's Google Flights API](https://serpapi.com/google-flights-api) document explicit layover-duration parameters when pre-filtered search is required; verify result coverage independently.

## Fictional quote comparison

Amounts and schedules here are invented and are not live prices.

| Flight | Comparable fare | Connection minutes | Connection context | Candidate |
|---|---:|---|---|---|
| A | $500 | None | Nonstop baseline | No |
| B | $620 | 720 | Same airport, mostly daytime | Yes, review |
| C | $510 | 720 | Same airport, mostly overnight | Yes, review timing |
| D | $480 | 360 + 360 | Two distinct connections | No |
| E | $490 | Unknown | Connection details absent | Unknown |
| F | $550 | 840 | Airport change reported | Yes by duration; separate transfer review |

Three of six observed itinerary rows meet the duration rule, but one of the six has missing duration data. Flight B costs $120 more than the comparable nonstop. A 12-hour connection in the night and one during the day may have very different usefulness. Two six-hour connections do not provide one 12-hour window.

## Before treating a connection as a city visit

A connection's scheduled duration is not the amount of time you can spend outside the airport. Verify entry/transit requirements with current official sources for the passenger, baggage handling, ticket protection, whether airports differ, arrival procedures, travel time both ways and security/boarding requirements. Keep a conservative return buffer. If these aren't established, leave the sightseeing feasibility unresolved. Do not treat public flight prices as immigration, transfer or booking confirmation.

A deliberate multi-day stopover is a separate selection problem. The TubeText input documentation for multi-city searches states that the first-leg options carry a whole-trip price; do not treat that as a fully selected sequence of each flight.

The example is a static filtering and review method. It does not perform an Actor run, verify a specific airport's entry requirements or book anything.
