# Verify a multi-city stopover fare before counting savings

In a [December 2026 flight discussion](https://www.reddit.com/r/cheapflights/comments/1yrz85p/boston_to_manila_roundtrip_for_673/), a traveler reported a $673 Boston–Manila round-trip offer. Adding a stopover appeared to preserve the price on two search interfaces, but the price changed after selection. The airline website reportedly directed the multi-city request to reservations because it included a partner flight. No final ticket or price was confirmed.

A permitted stopover and an unchanged total fare are different facts. A stopover surcharge can be zero while the fare category, eligible inventory, route or partner availability changes. [Air Canada's booking FAQ](https://www.aircanada.com/content/dam/aircanada/portal/html/dailog-box/booking-flow/booking_FAQs_en.html) describes limits on online multi-city and partner-segment booking, and explains that available fare brackets can change during shopping. That is not proof of the cause in the reported case.

## Keep separate evidence for each offer

1. Save the complete requested itinerary: in order, each city/airport pair and travel date, passenger count and types, cabin, currency, and the observation time. A stopover of several days and a normal connection are different itinerary requests.
2. Save the displayed total and where it was observed (search result, selected itinerary, seller quote or confirmed ticket). A search result is a candidate, not an issued ticket.
3. Save any applicable stopover rule, fare class and surcharge separately from the price. If you cannot confirm the rule applies to every requested segment and fare, record that uncertainty. Do not apply one offer's fare rule to another.
4. Confirm the full itinerary and total at the authorized seller; compare the same passenger count, fare conditions and inclusions. If the seller requires a reservation-agent quote, mark it as unverified until an actual quote is available. Do not treat unavailable checkout as a free or zero-price fare.

## Synthetic acceptance fixture

The following are invented values, not live prices or a claim about the reported flight.

| Requested itinerary | Search total | Stopover surcharge | Seller-stage evidence | Result |
| --- | ---: | ---: | --- | --- |
| A: ordinary round trip | $600 | Not applicable | $600 full itinerary quote | Quote observed |
| B: same trip with 3-night stopover | $600 | $0 if rule applies | $780 full itinerary quote | $180 higher than A, not a free trip |
| C: same stopover via partner | $600 | Unknown | Agent quote required; amount unknown | Unverified; not rankable as a confirmed quote |
| D: another multi-city itinerary | $550 | Unknown | Only first-leg candidate returned | Incomplete; not rankable as a confirmed quote |

B's search-stage difference is zero, but its seller-stage difference is $180. Do not attribute the difference to a surcharge without evidence. C and D have neither a confirmed fare nor a confirmed booking. For example, if D represents a whole-trip total on a first-leg row, that $550 is **not** the price of each individual leg: do not multiply it by the number of legs or add a second copy.

For the same search, a normal round trip and the stopover variant are separate itinerary keys. Keep later selected quotes separate from earlier observations. Missing later legs, missing prices and a telephone-only sales route are explicit statuses rather than zeroes. Report price shifts separately from rule eligibility.

## Where TubeText fits

[TubeText Google Flights API](https://apify.com/tubetext/google-flights-scraper) provides public fare observations and allows 2–6 dated legs in a multi-city request. Its current documentation says the multi-city results are options for the first leg, with prices covering the whole requested trip. The [output schema](https://apify.com/tubetext/google-flights-scraper/output-schema) documents the multi-city leg and whole-trip-price fields. Preserve the original request alongside the results.

The [input schema](https://apify.com/tubetext/google-flights-scraper/input-schema) supports adults 1–9 and optional seller/fare/bag information for the first 1–10 one-way options; that option does not verify a multi-city booking. The round-trip calendar varies the departure date while retaining trip length, so it does not enumerate arbitrary stopover durations or fix the return date. Use authorized seller evidence to fill those gaps. The Actor does not reserve or issue tickets, determine stopover eligibility, guarantee inventory, or give a final multi-city checkout price. Check current pricing and applicable Actor Start and result fees before use.

This checklist is for analytical comparison only. It is a static synthetic fixture, not a booking, a live fare test, or a guarantee of savings.
