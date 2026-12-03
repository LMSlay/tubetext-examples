# Compare city-level airfare with the cost from the actual airport

A search for a city can surface several airports. Use the airport codes on the itinerary before calling one fare cheaper. [Google Flights](https://support.google.com/travel/answer/2475306?co=GENIE.platform%3DDesktop&hl=en-EN) supports searching by city or airport. The [TubeText input schema](https://apify.com/tubetext/google-flights-scraper/input-schema) shows both airport-to-airport and city-to-city route codes.

| Fictional one-way option to the same city | Airfare | Transfer to the same destination | Fare plus transfer |
| --- | ---: | ---: | ---: |
| Arrive at airport A | $155 | $55 | $210 |
| Arrive at airport B | $175 | $14 | $189 |
| Arrive at airport C | $145 | Unknown at arrival time | Unknown |

Airport A is $20 cheaper in airfare than B, but is $21 more expensive once the example transfers are included. Airport C cannot be ranked on total cost until a transfer is verified; unknown is not free.

1. Keep fare searches comparable: dates, trip type, travelers, cabin, bag allowance, currency and price observation time. If comparing named airports separately, keep each route code rather than relabeling all rows with the city name.
2. Record the actual arrival and departure airports for each bound. For a round trip that uses two different airports, price both ground transfers separately. Check if transport runs at the actual arrival hour; a late arrival may change the available mode.
3. Show fare, transfer cost and door-to-door time separately. If a transfer requires a group fare, compare both sides at the same party size. Recheck the airline or seller before relying on the displayed airfare.

[TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper) documents route and date fare snapshots, not local transport quotes or booking. Here the airports, prices and transfers are invented; no flight lookup, Actor run or booking was made.
