# Distinguish party-size quote limits from codeshare seat inventory

A [recent SWISS traveler discussion](https://www.reddit.com/r/SwissAirlines/comments/1yrt1go/swiss_bangkok_airways_codeshare_max_4_seats/) reports that a family of five could not find a single five-passenger quote on a codeshare itinerary, even though the same search appeared to offer four seats. The traveler subsequently reported two confirmed reservations for three and two travelers but said the agent could not merge the reservations, only cross-reference them. The conversation does not establish the reason for the four-seat display, independently confirm ticket documents or predict reaccommodation after disruption.

The useful research question is not how to bypass a limit. It is how to distinguish public offer availability for a specified party from physical inventory and confirmed travel arrangements.

## Keep the evidence layers separate

| Evidence | Use | Does not establish |
| --- | --- | --- |
| Public search for an exact passenger mix and cabin | A returned offer or absence at a recorded time | Physical seats remaining, fare-class inventory or confirmed booking |
| Marketing flight number | The advertised service | Unique physical operation or separate inventory pool |
| Verified operating carrier and operating flight/date | A candidate match for the underlying operation | Whether two offers share the same available allocation |
| Owner-authorized seller's current price and availability validation | A current offer check for the precise party | Completed ticketing |
| Authorized reservation and ticket confirmation | Reservation-specific evidence | A guarantee of joint seating or future rebooking |

The [TubeText Google Flights input schema](https://apify.com/tubetext/google-flights-scraper/input-schema) exposes an adult-count parameter for 1–9 adults. It is not a complete passenger-type/age configuration for a family with children. The [output schema](https://apify.com/tubetext/google-flights-scraper/output-schema) describes itinerary legs, flight numbers, price and search status. Optional booking options describe sellers for selected one-way results. The schema is not a source of aircraft inventory, allocation agreements, reservation records or ticket issuance. Do not fabricate an operating carrier identifier from a marketed flight number if the underlying operating service is unverified.

[SWISS's ITA Airways partnership information](https://www.swiss.com/gb/en/discover/lufthansa-group/ita-airways) illustrates that one operating airline's flights can have several marketed numbers. It does not document the Bangkok Airways availability behavior in the traveler discussion. The [US DOT codeshare page](https://www.transportation.gov/policy/aviation-policy/licensing/code-sharing) explains the marketing/operating distinction; jurisdiction-specific disclosure rules vary. Amadeus's [developer FAQ](https://admin.developers.amadeus.com/self-service/apis-docs/guides/developer-guides/faq/) separately describes searching, validating an offer and creating an order. Public snapshots should not be treated as a held or issued order.

## Build a controlled, read-only observation sheet

1. Fix route, departure date, time zone, cabin, trip type, currency, seller/source and observation time. Record the exact party composition supported by that source. Do not compare adult-only searches as if they were the family itinerary.
2. For allowed public observations, compare explicitly supported passenger counts. Keep each priced itinerary separate. Distinguish no matching result, unavailable data and retrieval failure; missing price is not zero.
3. Preserve each advertised flight number. Only group marketing numbers under the same operating service when the operating carrier, flight, date and segment match verified disclosures. Retain the individual prices. Never add capacities across sellers or marketing numbers.
4. Label an abrupt change in matching offers across party sizes as a quote-boundary observation. It can reflect many causes, including fare-bucket availability, seller limitations or changed search conditions. It does not establish remaining physical seats.
5. For a real purchase, the traveler should seek authoritative confirmation from the seller or airline for the complete party, including whether a single reservation is possible and the implications for seating, children and disruptions. A cross-reference note is not itself proof of a merged reservation. Do not recommend splitting family reservations as a workaround.
6. Store private reservation identifiers and payment evidence only in the traveler's authorized system, not in public price monitoring or example datasets.

## Fictional observation

All data below are invented; they are not live flight prices. Assume one cabin, one date, one-way, USD, comparable search times and adult-only passenger counts.

| Marketing number | Verified operation | Adults | Search outcome | Group offer |
| --- | --- | ---: | --- | ---: |
| M100 | OP500 / same date | 2 | matching offer returned | $360 |
| M100 | OP500 / same date | 3 | matching offer returned | $540 |
| M100 | OP500 / same date | 4 | matching offer returned | $840 |
| M100 | OP500 / same date | 5 | no matching offer | unknown |
| N200 | OP500 / same date | 2 | matching offer returned | $400 |
| M100 | OP500 / same date | 6 | retrieval error | unknown |

The hypothetical per-adult quotes for rows 1 and 3 are $180 and $210. The five-adult quote is missing, not $0, and neither $900 (five times $180) nor $1,050 (five times $210) is a verified quote. The separate two- and three-adult snapshots are not a combined purchase, and $360 + $540 = $900 is only a sum of historical offers. The second marketing number shares the verified operation; it adds an offer, not proof of additional physical seats.

## Static checks

- Compare identical supported passenger types; do not substitute adults for children.
- Four returned seats at a price does not establish four physical seats remaining.
- Keep missing five-person offer separate from six-person retrieval failure.
- Count one verified underlying operation, but preserve both marketed numbers and their distinct prices.
- $840 / 4 = $210 per adult in the fictional offer only.
- $540 + $360 is not an authoritative combined quote or a booking guarantee.
- The traveler report of two confirmed bookings does not prove a merge or joint reaccommodation.
- Private ticket or inventory claims remain unknown unless the relevant authorization and source evidence exist.

This is a static diagnostic worksheet, not a live quote, reservation system, booking workaround, ticket verification or inventory guarantee. No Actor, airline reservation, account or payment was accessed or changed.
