# Audit booking-option coverage before ranking flight fares

A route export can have thirty flight rows and booking details on only a subset. That is enough to build a shortlist, but not enough to say you compared every seller or baggage-inclusive fare.

In the [TubeText Google Flights input schema](https://apify.com/tubetext/google-flights-scraper/input-schema), `bookingOptionsForTop` defaults to 0 (off) and requests details for the first N flights on **one-way** searches, up to 10. The [output schema](https://apify.com/tubetext/google-flights-scraper/output-schema) documents `bookingOptions`, `bookingOptionsCount`, and `bookingOptionsError`. The options, where present, can include seller, fare name, and checked-bag fees. Do not assume the same policy applies to a carry-on or a return ticket.

## Keep a coverage row alongside the fare table

- Record the route, search time, trip type, requested N, and flight-row count. Count flight rows with actual options separately from those with an explicit options error.
- When enrichment was off, say **not requested**. When the search is round-trip or multi-city, say **outside documented scope**. On a supported request, a missing list without an explicit error remains **unverified** unless you can independently determine it was outside the first N. Keep the original export order if you need to reason about that boundary.
- Count eligible fares with verified fees or inclusion for the traveler's exact bag and itinerary. A populated seller list is not proof that every fare in it has a usable bag quote. Report the comparison denominator, and confirm the exact terms with the seller before buying.

## Worked example (fictional)

A one-way search returns 30 flight rows and requests details for the first 5. Four rows have options, and one has an explicit options error. Of the 4 with options, only 2 include comparable baggage costs for the traveler's requirement.

Report **2 of 30 flights comparable on the requested bag; 4 with booking options, 1 options error, 25 outside the requested subset** (assuming the original first-five rows are known). If an unenriched flight has the lowest displayed price, it is still a candidate. It is not a confirmed winner with bags, and its missing options are not proof that the flight is unavailable.

Use the [same-bag fare comparison](./google-flights-compare-fares-with-bags.md) for the costs once you have comparable data. This is a static example, not a live query or a booking result.
