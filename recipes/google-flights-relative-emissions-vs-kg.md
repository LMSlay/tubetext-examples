# Compare Google Flights emissions without ranking the percentage labels

A flight marked 25% below typical can still show more estimated emissions than one marked 5% below typical. Google compares each estimate with the typical value for its searched route. The [Google Flights methodology](https://support.google.com/travel/answer/11116147) describes typical emissions as a route median and the displayed estimate as covering the selected number of passengers.

## Synthetic example: two nearby-airport searches

| Search | Estimated emissions | Route's typical estimate | Relative difference |
| --- | ---: | ---: | ---: |
| Route A | 600 kg CO₂e | 800 kg CO₂e | 25% below |
| Route B | 380 kg CO₂e | 400 kg CO₂e | 5% below |
| Route C | Unknown | Not compared | Unknown |

All example searches use the same passenger count and comparable cabin choices. Route A improves more against its own reference, but Route B has the lower absolute estimate. Route C has no comparable estimate: do not sort it as zero or count it as higher or lower without evidence. The figures are invented, not observed flight results.

## Keep the fare and estimate usable

- Match passengers, cabin, date, segments, and alternative airports. Record the displayed estimate with its unit and exact itinerary; do not compare a one-person result with a two-person result.
- Keep the fare, estimated CO₂e, and route-relative label in separate columns. Recheck booking terms and ground transport separately if changing airports.
- If offered, record the contrail impact label separately. Google's help describes it as predicted additional warming, not an observed number to add to the displayed estimate. A modeled estimate is not a measured flight footprint.

[TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper) can help build a fare shortlist. Use Google Flights itself to verify any emissions fields not documented in your export. This example does not claim the Actor exports them, and no Actor or booking was run.
