# Check for zero stops before calling a fare nonstop

A single flight number can cover a service that stops on the way. The [U.S. Department of Transportation's Fly Rights guide](https://www.transportation.gov/airconsumer/fly-rights) distinguishes a direct or through flight from a nonstop one. If your price alert promises no intermediate stop, use the recorded stop count, not the number of flight codes. [Google Flights](https://support.google.com/travel/answer/2475306) also offers a stop-count filter.

| Fictional one-way fare | Flight number | Reported stops | Price | Nonstop shortlist |
| --- | --- | ---: | ---: | --- |
| A | ZZ 101 | 1 | $195 | Exclude |
| B | ZZ 202 | 0 | $225 | Include |
| C | ZZ 303 | Unknown | $180 | Hold for verification |

For these sample rows, the cheapest **confirmed** nonstop fare is $225, not $195 or $180. Keep unknown distinct from zero, and don't use a route-wide minimum unless it was computed over the same nonstop-only scope. Compare fares for the same date, airports, travelers, cabin and baggage. For trips with a return, confirm the stops in each direction rather than assuming one reported number covers both legs. Verify the itinerary with the seller before purchase; a snapshot does not guarantee that price.

[TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper) documents flight numbers and stops on its sample flight row. For a saved JSON export, filter flight rows with a numeric zero `stops` field, not summary/calendar rows or values that were defaulted from missing data. A synthetic local fixture confirmed the $225 result and excluded missing and Boolean values. TubeText Labs maintains the Actor; no Actor, live search or booking was run.
