# Check dates before adding the cheapest fares in a multi-city flight loop

A sum of the cheapest fare on each route is not necessarily an itinerary you can take. In a [May 2026 discussion about multi-city flight loops](https://www.reddit.com/r/cheapflights/comments/1t5erc5/), the developer described combining cheap single-leg flights, and a user reported a suggested sequence whose dates ran backward. The developer explained that the unconstrained discovery mode was different from the date-aligned mode. [Google Flights' search guide](https://support.google.com/travel/answer/2475306?hl=en) also distinguishes selecting each leg and booking separate or self-transfer tickets.

## Require a feasible path before ranking by price

1. Collect candidate prices with the same currency, traveler count, cabin, airport pair, and exact departure date. For each candidate keep the actual departure and arrival date/time at the named airports and a quote timestamp. A calendar minimum without exact flight details is just a candidate, not a confirmed fit.
2. Walk the route in order. The next leg must depart after arrival plus the required stop duration or transfer buffer. If an arrival is after midnight, use the arrival date, not the previous departure date. Compare instants with airport time zones/offsets when necessary; calculate nights at the destination in local calendar dates.
3. Confirm the endpoint of each leg matches the next start airport or record the ground transfer needed. Check bag pickup, time to change airports, any access or transit requirements, and whether separate tickets protect a missed connection. If details are missing, mark the combination unverified; do not assume the buffer is enough.
4. Sum only the selected compatible fares. Add traveler-relevant costs such as baggage, ground transport and intermediate accommodation separately. Then re-check the exact quotes together before booking. A multi-city through quote is a separate alternative, not another leg to add.

## Fictional three-leg loop

One traveler in economy, same currency EUR, minimum two local nights in each intermediate city. Times below are hypothetical local times; destinations are in the same illustrative time zone in January.

| Leg | Cheapest standalone date and price | Compatible option |
| --- | --- | --- |
| A → B | Jan 10 22:00 → Jan 11 00:30, €20 | Same €20 |
| B → C | Jan 8 09:00 → Jan 8 11:00, €15 | Jan 13 09:00 → Jan 13 11:00, €35 |
| C → A | Jan 12 12:00 → Jan 12 14:00, €25 | Jan 15 12:00 → Jan 15 14:00, €45 |

The €60 independent minimum is not a feasible route. The compatible loop has two nights in B (11th and 12th) and two in C (13th and 14th), with €100 in illustrative airfare. If bags cost €20 and lodging €140, the illustrative total is €260 before any other expenses. For an alternate B departure on Jan 12, only one night has passed since the after-midnight arrival; reject it for this two-night requirement, regardless of its price. The €100 is a feasible combination in this toy table, not a proven global minimum or a real available fare.

[TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper/input-schema) documents fixed-route/date inputs and a calendar for up to 60 consecutive departure days (fixed length for round trips). It can also query a supplied sequence of two to six dated legs; the [README](https://apify.com/tubetext/google-flights-scraper) specifies that multi-city results give first-leg options priced for the whole trip, not a detailed independently selectable set of all legs. Reopen the search and verify every leg before treating it as a candidate booking. For individual one-way quotes you can compare dates yourself; the Actor does not enumerate arbitrary loops or optimize overnight/ground-transfer/baggage constraints. [Check pricing](https://apify.com/tubetext/google-flights-scraper/pricing) before searching. TubeText Labs maintains the linked Actor. This is a static worked example, not a live search or booking.
