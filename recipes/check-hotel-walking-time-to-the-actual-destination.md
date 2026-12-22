# Check hotel walking time to the actual destination

Hotel search often starts with an office, conference venue or attraction rather than the entire city. A low price and short straight-line distance do not guarantee a short walk. The actual route can cross a river, a railway, or a road that pedestrians cannot use.

In a [Google Maps discussion](https://www.reddit.com/r/GoogleMaps/comments/1t1p5j8/zooming_out/) in 2026 a traveler described having to keep track of the destination after the hotel search changed the map view, and manually assess which properties were within walking distance. The independent [hotel-compare project](https://github.com/Nitzan94/hotel-compare) documents a workflow that separates hotel retrieval from route estimates based on a specified start address. These are examples of the user task, not a live test or proof of TubeText customer demand.

## Why rank by the walking route, not the pin distance

Assume your target is a convention center's east entrance, you are staying two nights, and your maximum acceptable walk is 15 minutes. Here are fictional offers, all for the same party, dates, and price basis:

| Hotel | Straight-line distance to entrance | Walk estimate to that entrance | Example stay price | Route gate |
| --- | ---: | ---: | ---: | --- |
| A | 0.4 km | 18 min | $184 | outside limit |
| B | 0.9 km | 12 min | $200 | within limit |
| C | 0.6 km | unknown | $172 | unverified |

A looks closest on a map, C looks cheapest, but B is the only row with a verified-by-assumption estimate within this illustrative constraint. The numbers are invented. They do not describe actual routes, current availability, or booked prices.

## How to build a useful shortlist

1. Record the exact destination and entrance you need. Keep a consistent reference point; don't let a city-wide search or an ambiguous address change it.
2. Use [TubeText Google Hotels](https://apify.com/tubetext/google-hotels-scraper) to obtain hotel candidates for the requested dates and party. Its [public output schema](https://apify.com/tubetext/google-hotels-scraper/output-schema) includes property coordinates and optional `nearby` places with travel times. Check the identity and geographic area of each result before continuing.
3. Use an authorized mapping or routing source to check the walking route from each candidate's relevant entrance to the same destination. Retain direction, travel mode, the reference address or pin, route observation time and any accessibility or access constraints. A listed nearby station or landmark is not the same as the user's requested destination.
4. Keep straight-line distance as a candidate-screening column and route estimate as a separate value. Leave a missing estimate unknown, not zero or an assertion that a property is too far. For an arrival-time constraint, check the timing and conditions relevant to your actual journey.
5. Apply the distance/time constraint before comparing the matching quotes by total price. Recheck the chosen property, route and booking conditions before committing.

The existing Actor documents candidate pricing and location metadata, not an arbitrary-destination pedestrian route endpoint. The routing and final verification in this example are separate steps; no mapping API, hotel Actor or booking was run to produce this illustration.
