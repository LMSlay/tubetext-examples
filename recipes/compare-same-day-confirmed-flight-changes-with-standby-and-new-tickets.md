# Compare a same-day confirmed flight change with standby and a new ticket

A flight search may show an earlier departure for sale. That does not tell you whether an existing ticket can be moved onto that flight, or whether an airline will confirm a same-day change. Standby is not a confirmed seat even when it is listed as free.

Both [Delta's same-day change policy](https://www.delta.com/us/en/change-cancel/same-day-flight-change) and [American's same-day travel guide](https://www.aa.com/pubcontent/en_US/plan-travel/extras/same-day-travel.html) distinguish confirmed changes from standby and condition them on eligible routes, tickets, timing and availability. Delta's confirmed-change options can depend on the original ticket's fare class; American limits route/connection changes under its same-day program. Check the current rules for the actual ticket and carrier. These programs are not a substitute for verifying the live reservation.

## Static comparison

These are fictional quotes for a single passenger on the same travel date, in USD. The original confirmed ticket cost $260 and arrives at 18:00 local. The passenger hopes to arrive by 15:00.

| Option | Incremental cash today | Timing | Evidence |
|---|---:|---|---|
| Keep original | $0 | 18:00 | Existing confirmed ticket |
| Same-day confirmed change | $75 | 14:00 | Airline specifically confirms eligibility and change price; still needs completion |
| Standby for earlier flight | $0 fee | 13:00 only if cleared | Airline confirms eligibility, not seat; fallback original 18:00 retained in this fictional record |
| Buy separate new ticket | $225 | 12:00 | New fare quote; needs ticket issuance; original cancellation separately offers $150 future credit |
| Earlier public flight with unknown change status | Unknown | 11:00 | Public fare $190, no ticket-specific confirmation |

In this example, if the airline completes the $75 confirmed change, total cash paid for transportation becomes $335 ($260 + $75), and the earlier arrival is confirmed. If the same-day standby request does not clear and the original remains valid, arrival is still 18:00. Don't record a $0 option as a guaranteed early arrival.

If the passenger purchases the $225 new ticket and the airline actually issues a noncash $150 credit from the original, cash paid is $485 before any actual cash refund. The expected credit has a face value of $150, not $150 cash back. A hypothetical effective cost of $335 assumes the credit can be used at full value; if only $100 is eventually usable, effective cost would instead be $385; if none is used it remains $485. Record credit expiry, use restrictions and actual redemption separately. Do not cancel the existing ticket just because a search result looks better.

The $190 public fare is a quote to buy a new ticket, not a $190 change fee, and its ticket-specific change price remains unknown.

## Report alongside the fare table

- Exact traveler count, origin/destination, local dates/times, operating carrier and original ticket status.
- New ticket price and all applicable fees; separate confirmed-change quote, eligibility and validity window.
- Standby eligibility, whether the original reservation remains valid, whether the new seat has cleared, and confirmed fallback arrival. Do not infer these from a seat map.
- Amount paid, additional cash charge, actual posted cash refund, future airline credit and any fees. Never count an expected credit as posted cash.
- Explicit arrival deadline. If missing the deadline is costly, a pending standby request should stay outside the confirmed-arrival shortlist.
- New boarding pass/ticket confirmation and remaining segments after any completed change, especially on an itinerary with connections.

Verify with the carrier or original booking agent. If the airline has not confirmed a change or a new ticket has not been issued, the relevant earlier arrival remains unconfirmed. No action is implied by comparing these scenarios.

## Where TubeText fits

[TubeText Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper) exposes public search options, prices, airlines, stops and times for the requested route/date. Its [output schema](https://apify.com/tubetext/google-flights-scraper/output-schema) describes whole-party flight pricing and booking-option scope where available. Use public snapshots to identify candidate departures and compare new-fare quotations at the same party size.

It does not read your ticket, airline account, standby list, live fare-class availability for a confirmed change, payment or travel-credit records. Obtain that evidence from the authorized reservation separately. Never expose booking references, passenger names, or credentials in a shared report.

All quotes above are synthetic, not an Actor execution, booking, airline fee quote, or verified availability. Follow the carrier's current terms and use only authorized data.
