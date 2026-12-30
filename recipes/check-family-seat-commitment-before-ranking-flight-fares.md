# Check family seating before ranking flight fares

A lower Basic Economy fare can be a sensible option for a family, but a low fare, a carrier's family-seating commitment and a confirmed seat assignment are three different facts. Compare the same children and adults, not just the same headcount.

## Read the commitment at the correct age and reservation scope

The [US DOT family seating dashboard](https://www.transportation.gov/airconsumer/airline-family-seating-dashboard) (last updated September 5, 2025, checked December 30, 2026) summarizes voluntary carrier commitments for ages 13 and younger. It is not a live inventory feed or an assertion that every carrier has the same policy. Check the current carrier conditions, including the operating carrier for each leg.

For example, [American Airlines' customer service plan](https://www.aa.com/web/i18n/customer-service/support/customer-service-plan.html), updated August 26, 2026, gives a conditional guarantee through age 14, including Basic Economy. Its conditions encompass a common booking, available adjacent seats in the purchased cabin when booked, feasible aircraft layout, no smaller-aircraft substitution and appropriate reservation-wide seat-selection behavior. In Basic Economy that means skipping seat selection for the entire booking under the stated conditions. Altering seats after assignment can affect eligibility. When conditions fail, the carrier says it will still attempt to seat children beside an adult; that is not the same guarantee.

Check the airline's specific policy rather than applying the dashboard age cutoff to all tickets. A guarantee for one child next to an accompanying adult does not promise all four travelers the same row, specific seat numbers or preferred seats.

## Separate the quote, eligibility and assignment

Use a record per itinerary and operating segment:

- party composition and travel-date ages; adult and child counts, not merely four adult fares;
- quote time, carrier and seller, fare class and total for the actual party and currency;
- policy source/version, covered age, reservation relationship and layout/availability status;
- fee-free adjacent-seat commitment eligibility: confirmed, conditional/pending, or not established;
- optional seat-selection price for the actual requested configuration (if quoted);
- seat assignment evidence and time, independently of a policy commitment.

Do not infer that a blank seat map means no seats, that seats shown together on a map are retained, or that a carrier without a dashboard commitment always charges a fee. Check the itinerary and actual seller quote before payment; verify assignment in the carrier's booking record. The [DOT's tips for families](https://www.transportation.gov/resources/individuals/aviation-consumer-protection/tips-families-and-links-airline-webpages) explain how to check policy and choose seating options.

## Worked example (invented data, USD total for two adults and children aged 8 and 14)

Assume comparable nonstop flights and identical baggage requirements. The family needs each child next to one adult, not all four in one row. The amounts below are not real carrier prices.

| Candidate | Verified family fare | Policy check | Additional seating cost for requested arrangement | Comparable total |
|---|---:|---|---:|---:|
| A, Basic | 520 | Conditional adjacent-seat commitment through age 14; common booking, cabin availability and seat-selection conditions confirmed at booking | 0 under that commitment, assignment pending | 520 conditional |
| B, another fare | 580 | Required adjacent seating choices confirmed in this quote | 0 (included) | 580 |
| C, Basic | 480 | No qualifying commitment established; seller actually quotes selectable adjacent seats at 20 per traveler for this one leg | 80 | 560 |
| D, separate bookings | 490 | Child and accompanying adult on different reservations | unknown | unknown |

A's conditional total is 60 below B, but its seats are not assigned yet. If a confirmed assignment is essential now, only compare B and C after the seller confirms the requested configuration is selectable; C is 20 below B. D cannot be ranked using 490 as its comparable total. If the family instead wants all four in a particular row, obtain new optional-seat quotes; the child-adjacency commitment does not price that preference.

## Where TubeText fits

The [TubeText Google Flights API input schema](https://apify.com/tubetext/google-flights-scraper/input-schema) documents route/date/cabin and an `adults` count (1–9); its price is a total for the configured passengers. It currently does not expose a separate child age/passenger input. Therefore a search for four adults is only a route-discovery estimate, not the family fare in the example. Optional `bookingOptionsForTop` is limited to selected one-way results and documented seller/fare/bag detail. Do not treat it as child-seat-policy or live seat-map data.

Use the public flight candidates to shortlist options, then obtain the age-specific party quote, policy and seat confirmation from the airline or chosen seller. The Actor does not book, assign seats, guarantee adjacency or verify a private reservation. [Check current pricing](https://apify.com/tubetext/google-flights-scraper/pricing) before running it; result and start charges apply. This is a static comparison illustration, not a live fare or booking test.

Sources checked December 30, 2026. Conditions and inventory can change.
