# Keep different rates for the same hotel room

I maintain TubeText. This is a synthetic comparison, not a live booking, page reproduction, or Actor run.

A property and room name are useful for **grouping** offers, but they are not a unique quote. [Booking.com’s partner API docs](https://developers.booking.com/demand/docs/migration-guide/v3/migration-faqs) identify a product ID for a room-and-rate combination. Its [booking tutorial](https://developers.booking.com/demand/docs/accommodations/v3.3/accommodation-tutorial) also treats meal plan, cancellation terms and payment timing as selection details. This does not imply a public hotel search exposes those identifiers or every rate.

| Synthetic offer: same double room, same two-night stay | Keep or merge? |
| --- | --- |
| €180 total, room only, nonrefundable | Keep |
| €204 total, breakfast, free cancellation until the stated deadline | Keep separately |
| Same source returns the exact €204 offer twice with the same product ID and terms | Deduplicate this repeat for the comparison |

First match hotel, dates, occupancy and currency. Within a matching group, preserve seller, room type, meal plan, cancellation and payment conditions, and capture time. If there is a documented scoped provider offer ID, keep it. Without an ID, only collapse clear duplicates; two blank policy fields are not proof of identical terms. Keep a price change from a later observation as history rather than mistaking it for a duplicate.

[TubeText's Google Hotels output](https://apify.com/tubetext/google-hotels-scraper/output-schema) documents public hotel and optional booking-site price snapshots. It does not establish rate-plan IDs, full inventory, or final checkout terms. Use snapshots to shortlist, then verify the exact offer at the seller before comparing policy-sensitive rates. See [the cancellation deadline checklist](google-hotels-compare-cancellation-deadlines.md).
