# Check the interline checked-baggage rule before ranking codeshare fares

Two sellers can quote seats on the same physical flights with different marketing flight numbers, fare conditions or ticket structures. Do not calculate checked luggage charges using the longest flight's operating airline alone.

## Determine which baggage rules actually apply

For single-ticket interline journeys with an origin or ultimate ticketed destination in Canada, the [Canadian Transportation Agency interpretation note](https://otc-cta.gc.ca/eng/publication/interline-baggage-rules-canada-interpretation-note) explains the distinction between the carrier selecting the applicable rules and the carrier whose rules are selected. On eligible international itineraries, the first marketing carrier can select its own tariff or a Most Significant Carrier tariff under the conditioned IATA methodology. Tariff eligibility matters, and the same selected rules generally apply across the ticketed journey. The note explains the separate treatment of Canadian domestic trips and exceptions where a carrier has no applicable filed tariff.

For itineraries with a US ultimate ticketed origin or destination, [14 CFR § 399.87](https://www.govinfo.gov/content/pkg/CFR-2026-title14-vol4/xhtml/CFR-2026-title14-vol4-part399.html) addresses the continuity of baggage allowances and fees and the role of the marketing carrier on codeshare flights. The [US DOT's enforcement guidance](https://www.transportation.gov/sites/dot.gov/files/docs/EAPP_2_FAQ_2_0.pdf#page=36) also discusses the conditioned MSC methodology. Do not use airtime, aircraft type, who issued the receipt or the operating carrier name alone to select a rule.

For each candidate price:

1. Preserve the ticket grouping, ordered flight numbers (including marketing codes), actual operating carriers, departure dates, fare and party size. A journey in one cart or confirmation may still have separately issued tickets.
2. Ask the seller's actual fare details and baggage allowance to confirm the selected policy for that ticket and the needed bags. Record weight/size, number, direction, status/eligibility and the specific fee quote with taxes. Avoid summing price estimates from every operating airline for a through ticket.
3. For separately issued tickets, confirm each ticket's applicable charges and whether baggage must be claimed and checked again. Do not assume through-checking, even if one allowance applies consistently. Operating-carrier physical cabin limits, special baggage restrictions and customs procedures still matter. The [US DOT travel guide](https://www.transportation.gov/airconsumer/fly-rights) notes cases in which bags must be collected during a connection.

## Fictional one-way comparison

Imagine one adult, one ordinary checked bag, same dates and currency, and equivalent destination. Carriers and amounts below are invented; the bag fees are hypothetical seller-confirmed payable totals, **not** inferences from the airline names or real tariffs.

| Offer | Ticket/first flight evidence | Airfare | Incremental checked-bag charge | Total |
| --- | --- | ---: | ---: | ---: |
| A | Single ticket; marketing carrier X, operated by Y | $260 | $25 | $285 |
| B | Single ticket; marketing carrier Y, same physical flights | $245 | $60 | $305 |
| C | Two separate tickets, both fees confirmed | $220 | $35 + $45 | $300 |
| D | Ticket rule unconfirmed | $230 | Unknown | Not ranked |

A is $20 less than B despite costing $15 more before baggage. C has the cheapest base fare among known totals but costs $300 before any separate-ticket transfer risk. D is unresolved, not a $230 all-in fare. These numbers do not imply a change in marketing carrier always changes the allowance: the seller's selected tariff and fare conditions must be confirmed. If a quoted subtotal already includes the checked bag, do not add it again.

The [Air Canada baggage calculator](https://www.aircanada.com/us/en/aco/home/plan/baggage/checked.html) also distinguishes estimates for its own flights from exact allowance on an issued ticket and warns that partner-carrier rules may apply. For a real decision, verify the current ticket-specific conditions, rather than use a general carrier chart or this example as a fee quote.

## Where TubeText fits

[TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper#output-example) documents public flight-price rows and optional booking details for selected one-way flight results. Use these to shortlist itineraries. Do not assume the public feed provides every marketing carrier, fare basis, selected baggage tariff, ticket grouping or final fee amount. Confirm the actual carrier or seller booking disclosure and keep unavailable fields unknown.

This is a static price-comparison worksheet checked against cited guidance on December 29, 2026, not a legal determination for a particular ticket, real fare quote, booking or paid Actor run.
