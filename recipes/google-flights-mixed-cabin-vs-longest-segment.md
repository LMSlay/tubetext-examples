# Check the longest flight before comparing mixed-cabin fares

A search set to Business Class is not proof that every flight in a result is in Business. A mixed-cabin booking can place you in different classes on different segments. Compare what is offered on the long flight you care about, not just the lowest total or the first segment's cabin.

[Google Flights Help](https://support.google.com/travel/answer/2475306?hl=en) shows how to filter by cabin class. [Cathay's mixed-cabin FAQ](https://www.cathaypacific.com/cx/en_US/faqs/flight-booking/fare-classes/what-is-a-mixed-cabin-itinerary.html) gives one airline example of a connecting flight booked in a lower cabin. Neither source determines the cabin on a particular fare you found.

## Worked example: same route, different long-haul cabin

These are invented dollar prices for the same route, date, passenger count, and segment durations. Suppose your requirement is Business on the 10-hour segment, and no preference on the connection.

| Total | 1-hour connection | 10-hour segment | Meets the requirement? |
| --- | --- | --- | --- |
| $940 | Business | Economy | No |
| $1,180 | Economy | Business | Yes |
| $1,290 | Business | Business | Yes |
| $1,020 | Business | Not shown | Unknown |

The cheapest confirmed match is **$1,180**, not the lowest headline price of $940. If you need Business throughout, the cheapest confirmed match in this sample is $1,290. The unknown option might be better, but don't count it without checking.

1. Open the itinerary details and record the operating flight, duration and cabin for each segment, including the return if it matters. Treat an unclear segment as unknown.
2. Verify the same itinerary and cabin details with the final seller. Seat features, baggage and change rules can still differ even when a cabin label matches.
3. [TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper/input-schema) documents a `cabin` search input. Use it to shortlist fares, not as independent evidence of the cabin on each segment. Verify segment details separately rather than filling them from the input value.

The filter and price comparisons were checked on synthetic rows only. No live fare, checkout or Actor run was tested.
