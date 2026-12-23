# Keep fare-drop alerts separate from credits on an existing airline ticket

A traveler who has already paid for a flight may notice a lower public fare later. Reporting the price change is useful; reporting a refund or credit that the seller has not offered is not.

## What a fare snapshot can answer

[TubeText Google Flights](https://apify.com/tubetext/google-flights-scraper) is a fare research tool, not a booking service. Its [published output schema](https://apify.com/tubetext/google-flights-scraper/output-schema) documents flight numbers, legs, total passenger price, currency and optional one-way booking options with seller, fare name and baggage fees.

Compare the same itinerary and dates, marketing and operating carrier, passenger count, currency, seller and fare product. Route-level price history alone is not enough. A matching advertised fare name is still not proof that the old ticket can be exchanged into that fare or that existing seat assignments will be kept.

Google's [flight price tracking help](https://support.google.com/travel/answer/6235879) describes tracking prices for a trip or flight. That does not provide an exchange quote for an issued ticket.

## Fictional example

Assume a party of two already bought an illustrative one-way flight directly from an airline for $800 in total. They selected adjoining seats. All prices below are invented, not live fares. The original ticket is kept intact.

| Observation | Quoted total for two | What we know | Review disposition |
|---|---:|---|---|
| Same flight and seller; advertised regular economy | $720 | Appears comparable; exact terms and exchange quote unverified | $80 lower published candidate, not a credit |
| Same flight, basic economy | $630 | Different fare product and restrictions | Exclude from like-for-like comparison |
| Same flight, third-party seller | $690 | Terms and seat treatment not confirmed | Different seller; cannot treat as direct exchange |
| Different departure on same route | $660 | Different flight | Separate alternative, not same-ticket repricing |
| Original seller's change preview | — | No exchange option or quote returned | Credit unknown; retain original booking |

The $80 first-row difference is $800 minus $720. It is not $80 owed to the traveler. The $630 result is not a $170 savings comparison for the existing fare conditions.

Suppose a later authenticated change preview from the original seller explicitly offers a $40 travel credit and confirms the existing seats. That is a **quoted credit** of $40 for the described change. Do not label it as received until the transaction and credit are actually confirmed. Check any expiry, restrictions and additional cost before evaluating the offer.

## Safe workflow for a travel team

1. Save the timestamp, search parameters, flight numbers, seller, currency and fare product with each public quote.
2. Keep the original ticket's actual conditions and optional purchases in a separate, access-controlled record. Never put reservation codes or passenger details in a shared comparison.
3. Flag only candidates that match the requested trip. If any material condition is unknown, mark it unknown rather than creating a savings figure.
4. Ask the passenger or authorized travel manager to verify the change offer through the original seller's official booking management, without canceling or modifying the original ticket just to check a price. If the seller does not provide an offer, retain the current booking.
5. Report the quoted amount, what form of credit or refund it represents, and whether the passenger accepted and received it as separate states.

In the US, the [Department of Transportation's current ticket-purchase guidance](https://www.transportation.gov/individuals/aviation-consumer-protection/buying-ticket) explains the 24-hour hold-or-refund rule for qualifying advance airline bookings and its limitations, including third-party bookings. It does not make a later price drop a general entitlement to a difference refund. Check the actual ticket rules and applicable law rather than inferring eligibility from a price result.

This is an illustrative review checklist. No ticket was searched live, purchased, canceled or exchanged, and no Actor was run. Prices can change before an exchange is completed.
