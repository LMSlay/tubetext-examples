# Verify the hotel identity before accepting a "better deal"

A lower price is only comparable if the new offer is for the intended property. A checkout suggestion can be for another location, even when the brand, city label, currency or image look familiar.

[Booking.com's hotel-booking guide](https://www.booking.com/articles/hotel-booking-mistakes-to-avoid.html) recommends checking the exact property address against a map and the hotel's own website, especially for similarly named properties. This checklist makes that check explicit before any payment.

## Capture the original property and the replacement separately

For each offer, record the following from authorized sources:

- Booking site and its property identifier or canonical property URL.
- Full property name, street address, city, region, country and postal code, cross-checked against the official hotel property page.
- Check-in/out dates, occupancy, room and cancellation terms, total price and currency, and the source/time of capture.

A hotel identifier is scoped to its booking platform. Do not compare bare numeric IDs between different travel sites as if they share a universal namespace. Match an exact address and explicit cross-platform property evidence before joining records from different platforms. Keep owner-supplied or official confirmations separate from public search snapshots.

## Fictional example: evaluate identity before price

Intended property: Harbour Hotel, 10 Example Quay, Portville, Region A, Country A. The following are invented offers, addresses, and identifiers.

| Proposed offer | Platform-scoped ID | Verified address | Total | Decision |
| --- | --- | --- | ---: | --- |
| Original | Site One / 101 | 10 Example Quay, Portville, Region A, Country A | USD 160 | Baseline |
| Cheaper, same picture | Site One / 202 | 10 Example Quay, Portville, Region B, Country B | USD 110 | Different country: stop |
| Same chain and region | Site One / 303 | 90 Example Quay, Portville, Region A, Country A | USD 135 | Different property: stop |
| Different booking site | Site Two / 808 | 10 Example Quay, Portville, Region A, Country A | USD 145 | Verify official cross-platform match first |
| Same-looking title | Unknown | Address unavailable | USD 100 | Identity unknown: stop |

The apparent saving on the second row is USD 50, but it says nothing about the intended property. An independently confirmed match permits a *price and terms comparison*, not automatic acceptance. If the ID from the original booking platform is unchanged but its address appears inconsistent, resolve the discrepancy before paying.

After accepting a legitimate replacement offer, confirm the final property's address, reservation details and local times again on the checkout page and receipt. Where a cancellation deadline is stated, record the exact date/time and applicable zone from the actual terms, not merely your device clock. This guide does not calculate cancellation rights or refund eligibility. Contact the booking service or hotel through its official channels if the confirmation is wrong.

## Where TubeText fits

The [Agoda Reviews Actor schema](https://apify.com/tubetext/agoda-reviews-scraper/output-schema) has `type` (hotel/review/insights), `status`, `hotelId` (Agoda property ID), `hotelName`, `city`, and `country`. Those fields are optional; some appear on hotel rows rather than every review. The `source` of a review identifies its review origin, not a second booking-platform property ID. Use the [documented direct Agoda link option](https://apify.com/tubetext/agoda-reviews-scraper) when a name search resolves to the wrong property. Independently verify the street address: do not rely on a required address field in the published output schema.

Group reviews using the Agoda property ID and preserve their origin separately. Missing/failed rows or mismatched identity are not evidence for the intended hotel. Only compare review summaries after the property is confirmed; a high review score cannot resolve a property mismatch. This is a review-data product, not a checkout tool, reservation verification service, authoritative identity registry or price guarantee. Consult the [current pricing](https://apify.com/tubetext/agoda-reviews-scraper/pricing) before running it: review, hotel summary, optional AI and Actor Start charges are separate.

All offers above are static examples. No Actor call, booking or payment was made.
