# Check an airline-initiated schedule change before repricing a flight

A fresh public fare is a useful replacement quote, not proof of the cost of changing an existing ticket. For a flight to, from or within the US, keep the carrier's change notice and the traveler's response separate from the replacement search.

## Record both itineraries

Use the original ticket and the airline's actual notice, not two search snapshots, for this comparison. Normalize times to timezone-aware instants, preserving local dates and airport codes. Compare the first departure and final arrival of the affected itinerary, not a connection's clock time.

For the US DOT significant-change screening, the time thresholds are inclusive: 3 hours for domestic travel, 6 for international travel. Compare an earlier first departure or a later final arrival, not the absolute change in either timestamp. A changed origin or destination, added connections or involuntary cabin downgrade may qualify without crossing those time thresholds. The DOT also identifies accessibility-related changes for travelers with disabilities; review these separately. The rule concerns airline-initiated changes; a lower public fare is not such a change.

## Static example

These are invented independent cases; the traveler has not yet accepted or declined an offer.

| Case | Carrier's change | Screening result |
|---|---|---|
| A | Domestic arrival +180 min | Time threshold met |
| B | Domestic arrival +179 min | Time threshold not met |
| C | International departure −360 min | Time threshold met |
| D | International departure −359 min | Time threshold not met |
| E | Domestic departure +180 min, final arrival unchanged | Neither time criterion met |
| F | Domestic arrival −180 min, departure unchanged | Neither time criterion met |
| G | Origin airport changed, 30 min difference | Airport-change criterion |
| H | One stop instead of nonstop, 60 min difference | Additional-connection criterion |
| I | Involuntary business-to-economy downgrade | Cabin-change criterion |

A negative result in one column does not rule out another qualifying change, cancellation, carrier-specific flexibility, or a different jurisdiction. If a traveler accepts the alternative and travels, do not count a full refund under the DOT rule; a downgrade while traveling has a distinct fare-difference rule.

## Model the choice, not an assumed refund

Suppose the original $480 domestic ticket has a qualifying change, the airline offers a suitable alternative with no additional fare, and a new independently available fare costs $360. If the $480 original ticket refund is confirmed and the traveler declines the offered travel and compensation, the modeled net difference from the original trip cost is $120. If the traveler takes the rebooking, the new purchase is unnecessary. If refund eligibility or refund amount is unverified, record the replacement cost and refund amount separately as unknown; do not report $120 as savings. Compare equivalent passengers, baggage, cabin, airports, dates and payment currency.

Retain the notice, acceptance status, original merchant of record, refund status and checkout quote as separate fields. The original payment and the refund actually received should reconcile independently. Never automatically cancel, decline a carrier offer or buy a replacement based on a public fare feed.

## Data scope

[TubeText Google Flights API](https://apify.com/tubetext/google-flights-scraper) can provide public fare snapshots by route/date with prices, airlines, stops and times. Use the [input](https://apify.com/tubetext/google-flights-scraper/input-schema) and [output](https://apify.com/tubetext/google-flights-scraper/output-schema) descriptions to select the public replacement search. It is not a reservation system; it cannot see your original ticket, private change offer, refund rights, merchant payment or ticket state. Public quotes can differ at checkout. No Actor or booking was executed for this example. See current Actor pricing and start fees before running.

Source: [US DOT consumer refund guidance](https://www.transportation.gov/individuals/aviation-consumer-protection/refunds) (checked 2026-12-30). The rule is specific to covered US itineraries; other jurisdictions and airline terms differ. This is a comparison checklist, not a determination of an individual claim.
