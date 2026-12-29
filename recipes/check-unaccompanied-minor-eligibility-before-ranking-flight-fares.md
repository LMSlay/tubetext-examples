# Check unaccompanied-minor eligibility before ranking flight fares

The cheapest airfare for an ordinary passenger is not necessarily a valid option for a child traveling alone. Compare airline acceptance, service availability and the complete cost before ranking.

## First verify the exact flight and child's age

Record age on the date of each journey, operating carriers, flight numbers, nonstop vs connection, transfer airports, whether a connection is overnight, and whether each carrier permits the itinerary and has space for the required service. A marketing carrier code is not proof that the operating carrier accepts the service. Do not assume the absence of a service price means it is free.

Two examples of current carrier-specific rules, checked December 29, 2026:

- [American Airlines: children traveling alone](https://www.aa.com/web/i18n/travel-info/special-assistance/unaccompanied-minors.html?locale=en_US) requires the service for solo children ages 5–14; ages 5–7 may fly nonstop only. The airline specifies permitted connection airports for older children, rules out other-airline codeshares and overnight connections for the service, and requires phone booking. Its published service charge is USD 150 each way plus applicable tax, including same-flight siblings under the policy.
- [Delta: unaccompanied minors](https://www.delta.com/us/en/children-infant-travel/unaccompanied-minor-program) also requires the service for solo ages 5–14 and limits ages 5–7 to eligible nonstop flights. Its own service price is USD 150 per direction for up to four children traveling together (other departure currencies and partner-operated fees may apply). Check its route, operating-carrier, time and booking requirements.

These are not universal rules and neither source guarantees capacity for a particular flight. For international travel, verify the airline and applicable authorities' documentation requirements directly. Do not expose children's personal data in a shared price comparison.

## Synthetic domestic example for a seven-year-old traveling alone

Assume the airline's own fare quote matches the same dates and child and the service is confirmed available where indicated. For American Airlines domestic travel, use the published USD 150 service fee and 7% tax on that fee in this example.

| Candidate | Ticket fare | Service status | Total before other ancillaries |
|---|---:|---|---:|
| One AA connection | $180 | Ineligible at age seven | Not a candidate |
| AA nonstop, service confirmed | $230 | Required; confirmed | $390.50 |
| Other airline nonstop | $210 | Policy/capacity/fee unknown | Unknown |

A lower ticket fare cannot outrank an ineligible flight. An unknown service fee cannot be counted as zero. An AA domestic round trip where the same conditions apply in both directions adds $321.00 in service fees including the assumed applicable tax, not four individual charges for two legs per direction. For eligible siblings on the same flight, check the carrier's group coverage rather than blindly multiplying the fee by passenger count; always include each person's airfare.

## How a price-data API fits

The [TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper) documents flight prices, dates, stops and itinerary observations. Its [output schema](https://apify.com/tubetext/google-flights-scraper/output-schema) describes total price for the requested passenger group. A public search can help a parent or authorized travel planner find candidate flights, not verify unaccompanied-minor service availability, obtain consent, issue tickets, determine documents, or guarantee eligibility.

Keep the source quote and passenger/itinerary scope, service fee and acceptance evidence separate; exclude known-ineligible options and leave unresolved candidates out of a confirmed-price ranking. Confirm acceptance and complete cost with the carrier before making travel decisions. The examples above are illustrative, not real fare quotes; no Actor was run. Its [pricing](https://apify.com/tubetext/google-flights-scraper/pricing) describes collection charges, separate from travel costs.
