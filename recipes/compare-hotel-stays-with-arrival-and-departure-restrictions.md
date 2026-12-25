# Compare hotel stays with minimum-stay, arrival and departure restrictions

**Static example, not live availability or a booking.** A hotel may appear unavailable for Friday night alone but show a price for Friday through Sunday. The change in search result can be useful evidence, not proof that rooms are sold out or that a particular minimum-stay rule is configured.

A [December 2026 traveler discussion](https://www.reddit.com/r/Hilton/comments/1ynop53/looking_at_a_couple_hiltons_in_vegas_why_are_they/) describes this exact symptom for a Las Vegas property. Respondents suggested a minimum stay, but the property rule and final one-night booking were not confirmed.

## Distinguish itinerary rules from stock

[Google Hotel Prices' availability documentation](https://developers.google.com/hotels/hotel-prices/dev-guide/ari-availability-message) distinguishes a room-and-rate product's nightly availability, arrival/departure restrictions, minimum and maximum stay lengths, and stay-through restrictions. [Booking.com's inventory/restrictions guide](https://developers.booking.com/connectivity/docs/b_xml-availability) also distinguishes a minimum on an arrival date from the restriction that applies to stays overlapping a date. Closing a room/rate for sale need not erase its stored inventory or rate.

Keep the occupied night interval as [arrival, checkout); evaluate a departure restriction on the actual checkout date, not on the last occupied night. Arrival constraints apply to the arrival date. Exact stay patterns and booking lead-time rules are different conditions. A missing restriction value is unknown unless a source explicitly documents its default and the product inherits that default.

## Work with the public price snapshot

[TubeText's Google Hotels tool](https://apify.com/tubetext/google-hotels-scraper) documents public prices for chosen dates and optional booking sources and a fixed-length calendar. Its [input specification](https://apify.com/tubetext/google-hotels-scraper/api/openapi) includes calendarHotelUrls, calendarDays and calendarNights (one to thirty nights). Use a calendar for each required length, not a single one-night calendar as evidence of all possible stays. Its [output schema](https://apify.com/tubetext/google-hotels-scraper/output-schema) documents price and status fields, not authoritative provider room-rate inventory or hidden stay restrictions. Optional offers and calendar rows have separate fees; check the current pricing page before running an authorized query.

For a permitted public snapshot or licensed export, record:

- property identifier, arrival and checkout dates in property local date terms, number of nights, occupants, currency, source/vendor, capture time;
- room/rate terms when known, cancellation conditions and tax/fee inclusion;
- observed quote, no displayed quote, absent property, or request failure, separately; do not treat an error as sold out;
- if available through authorized property records, explicitly reported inventory and restriction type, applicable date, room/rate, and policy version.

Public search prices can change, and missing cached prices are possible. See [Google's prices and booking rules](https://support.google.com/hotelprices/answer/6064419?hl=en) and [cache coverage report](https://support.google.com/hotelprices/answer/19006249). A pattern can help prioritize investigation but cannot substitute for a provider's direct confirmation.

## Fictional comparison grid

All rates below are invented USD totals for equivalent occupancy, tax basis and capture time. A dash is not a zero-priced night. The following are independent illustrative cases, not live results from one property.

| Case | One night Fri–Sat | Two nights Fri–Sun | Other evidence | Interpretation |
|---|---:|---:|---|---|
| A | No quote | $180 | No private restrictions | Possible stay-dependent rule; reason unverified |
| B | No quote | $180 | Authorized rate says minimum two nights on Fri arrival | Confirmed restriction for that rate only |
| C | No quote | $180 | Authorized rate says Saturday checkout closed | Departure constraint can create same pattern |
| D | Error | $200 | One-night request failed | One-night result unknown |
| E | $140 standard | $210 package | Package has two-night minimum | Package eligibility differs; property not closed |
| F | $105 at another property | $180 at A | Traveler needs only Friday | Compare actual required itinerary, not $90 average for A |

If case A offers two nights for $180, its $90 average is not a bookable one-night price. The traveler who only needs one night has an observed $105 offer at the other property; the observed $180 itinerary is $75 more in total and includes an extra night. Do not advertise $15 savings from comparing the wrong denominators.

An authorized property might also have a stay-through minimum of three nights on Saturday. A one-night Friday stay ending Saturday does not occupy Saturday, but a Friday-to-Sunday itinerary does. Verify each applicable night and any checkout-only rule independently; one label cannot replace the other.

## Before a decision

Compare the exact itinerary and displayed total with the provider's current booking page and identical guest count/terms. Retain missing values and avoid inferring why an offer disappeared from the observed matrix. A documented minimum for a promotion does not establish a universal property rule. Award or certificate eligibility, private exceptions and modification rules are outside this price-snapshot workflow; use the authorized provider's published policy or confirmation rather than assume the ability to shorten a reservation.

No hotel account, inventory API, private restriction record, Actor or booking was used. This example only illustrates decision logic with fictional rows.
