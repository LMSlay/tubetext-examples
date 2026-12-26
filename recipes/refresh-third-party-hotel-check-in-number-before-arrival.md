# Refresh a third-party hotel check-in number before arrival

A [traveller discussion](https://www.reddit.com/r/hotels/comments/1wsgjzq/reservations_portal_thirdparty_hotel_booking/) describes being given several supplier references that the property did not recognize. The intermediary said a separate hotel reference would arrive closer to check-in. Another commenter reports a successful stay; a later commenter reports being quoted a large change fee. These are different customers and separate outcomes. The original customer's eventual check-in or refund is not established.

A reservation can have multiple identifiers. A supplier's statement that a booking is confirmed is not the same as independent confirmation by the property. A price search cannot resolve this discrepancy.

## Versioned check-in references

Booking.com's [accommodation order details](https://developers.booking.com/demand/docs/orders-api/order-details-accommodations) distinguish order ID, reservation ID, accommodation ID, current status and room-level reservation IDs. For eligible third-party inventory (TPI), the provider may return a mutable `third_party_inventory.checkin_number`. The documented workflow recommends fetching the order again two days before arrival and using the latest reference. Its [TPI reporting guide (v3.3)](https://developers.booking.com/demand/docs/accommodations/tpi/reporting-tpi-rates) likewise calls for fetching the latest details before check-in and using the affiliate ID relevant to the booking.

These are examples of one provider's authorized integration, not proof that the intermediary in the discussion uses Booking.com, follows the same timing, or has a room allocated.

## A synthetic record

All values and IDs here are fictional. The check-in date is January 15; each record belongs to one authorized provider and one reservation.

| Date checked | Source | Order / reservation | Room reservation | Returned check-in alias | What is known |
|---|---|---|---|---|---|
| Jan 2 | Provider | O-1 / R-1 | ROOM-1 | null | Provider reports confirmed; hotel reference not available |
| Jan 8 | Provider | O-1 / R-1 | ROOM-1 | TEST-A | Provider issued a reference; property confirmation unknown |
| Jan 13 | Provider | O-1 / R-1 | ROOM-1 | TEST-B | Updated provider reference; TEST-A is superseded |
| Jan 13 | Property via authorized contact | O-1 / R-1 | ROOM-1 | TEST-B | Fictional property confirms matching stay dates |
| Jan 13 | Provider | O-2 / R-2 | ROOM-2 | TEST-C | Separate reservation, not a replacement for R-1 |

A consumer-facing handoff prepared on Jan 13 should use TEST-B for R-1, not TEST-A or TEST-C. The prior aliases remain in the audit history; do not publish real reference numbers, guest identities or PINs to a public dataset.

If the Jan 13 request times out, or returns no check-in reference, record a failed retrieval or missing field rather than confirming the old alias. Verify through the authorized booking channel. If the latest record instead reports cancellation, don't represent an old reference as an active room.

## Checklist for a travel workflow

1. Keep order, reservation, room, supplier, and property references separate, with their source namespace. Do not identify the reservation solely by a mutable alias or a hotel name.
2. Select the right order and affiliate context before making any post-booking query. Within Booking.com's documented TPI schema, inspect `inventory.third_party` explicitly; an ID pattern or absent check-in number cannot establish the inventory type.
3. Preserve the time and status of each response and distinguish an unavailable field, a successful updated record, a failed retrieval, a property confirmation, and an actual completed stay.
4. Confirm arrival dates, room allocation and current status using the authorized order and property sources. Keep price, payment captured, cancellation terms, change quote and refund credited as separate fields. A quoted change fee is not money paid.
5. If a property cannot match the latest reference, keep the discrepancy open and handle it through the authorized provider/support channel; do not infer a confirmed stay from an earlier response or public room availability.
6. Use the documented retrieval timing for the specific provider. A two-day refresh in Booking.com's documented TPI flow is not a universal rule for all intermediaries.

## Where hotel research fits

[TubeText Google Hotels Scraper](https://apify.com/tubetext/google-hotels-scraper) documents publicly displayed nightly/total rates, location and optional booking-site offers. [Agoda Reviews Scraper](https://apify.com/tubetext/agoda-reviews-scraper) documents published guest reviews. These help research a property or compare displayed offers; they do not retrieve private bookings, verify a supplier's check-in reference, allocate a room, confirm a completed stay, or verify actual refund credit. Use only data you have permission to access and reuse.

If your job begins *after* an accommodation order was placed, use the authorized booking-provider workflow for that order. Do not buy an extra hotel room just to demonstrate that an existing booking is valid.

*TubeText Labs — static illustration based on public documentation, not a booking or API execution.*
