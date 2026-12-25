# Distinguish overlapping hotel bookings from reservation updates

For hotel reputation analysts and travel operations teams, a public review mentioning a second room charge is a useful investigation signal, not a verified duplicate booking. Distinguish the reservation's identity, lifecycle, occupancy and payment records before interpreting the complaint.

## Why this matters

In a [December 2026 traveler discussion](https://www.reddit.com/r/askhotels/comments/1yo3ozb/hotel_charged_me_for_a_second_reservation_but/), a prepaid OTA guest reported a second direct reservation for the same nights, a charge at checkout, and an inconsistent cancellation status. The traveler acknowledged that an accidental second booking was possible. The public discussion does not establish which reservation was used, what caused the discrepancy, or the outcome of the payment dispute.

Expedia Group's [reservation delivery documentation](https://connectivityportal.expediagroup.com/documentation/expedia/booking_apis/reservations/res_delivery/) describes a persistent reservation ID through creation, modification and cancellation, contrasted with transaction-specific confirmation tokens and codes. A new notification or confirmation code is not necessarily a new reservation. The [reservation retrieval documentation](https://connectivityportal.expediagroup.com/documentation/expedia/booking_apis/reservations/res_retrieval/) describes authorized partner queries by property, reservation IDs, date and status. [Rapid lodging retrieval](https://developers.expediagroup.com/rapid/lodging/?locale=en_US) can return current booking status and relevant confirmation numbers for authorized bookings.

## Evidence checklist

1. From public reviews, capture the reported symptom, property, source and review date. Keep reported facts separate from speculation. Do not treat a reviewer handle, room type or stay month as a unique guest or booking identifier.
2. If you operate the property or have explicit authorization to access booking records, retain the property identifier, source channel, stable reservation ID, source version or event timestamp, check-in/out, booked room quantity and explicit identity mappings. The same local-looking ID in two unrelated source systems does not establish the same reservation.
3. Deduplicate lifecycle updates within the same scoped reservation. Keep event confirmations as separate audit records. Re-read current state when event order is uncertain; do not let older events replace newer verified state.
4. Compare independently identified reservations at the same property for overlap in the half-open interval [arrival, departure). Same dates and an approved pseudonymous guest match make a **candidate**, not proof of duplicate booking; family/group/multiple-room bookings and rebookings can be intentional.
5. Keep check-in/occupancy, cancellation, no-show, payment authorizations, captured amounts and refunds in separate records. A canceled status alone does not prove a refund, and one apparent room stay does not establish the reason for all charges. Compare authorized invoices and payment records separately.
6. Route the case to the authorized booking/finance team. Never auto-cancel or refund merely from a text classifier, a match on dates, or an unverified review.

## Fabricated example (not actual reservations)

| Property | Channel | Stable ID | Transaction token | Nights | Event |
|---|---|---|---|---|---|
| H1 | OTA | A1 | t1 | Dec 1–3 | Created |
| H1 | OTA | A1 | t2 | Dec 1–3 | Modified |
| H1 | OTA | A1 | t3 | Dec 1–3 | Cancelled |
| H1 | Direct | D1 | r1 | Dec 1–3 | Created |
| H1 | Direct | D2 | r2 | Dec 3–4 | Created |

A1 has three transaction events but is one reservation. A1 and D1 overlap historically; current state and booking/payment evidence must be reconciled before any conclusion. D2 begins at checkout, so there is no night overlap with A1. If two unrelated channels both label a reservation A1, do not merge them without an authoritative crosswalk.

## Where TubeText fits

The [Agoda & Booking.com Reviews API on Apify](https://apify.com/tubetext/agoda-reviews-scraper/output-schema) documents public review fields such as `hotelId`, `source`, `text`, `reviewDate`, `stayMonth`, `roomType` and `hotelResponse`. The tool can help surface customer-reported booking/charge confusion for manual review, using a bounded sample of publicly available review texts. It does not supply private reservation IDs, guest identity crosswalks, check-in ledgers, invoices or bank transactions. A sample cannot establish the rate of duplicate reservations across all bookings.

Current review, optional report and Actor Start fees are separately listed in the [pricing page](https://apify.com/tubetext/agoda-reviews-scraper/pricing). Check pricing and input limits before a run.

This is a static workflow example. Six fictional identity/overlap checks were performed against the example logic, not against live hotel data, and no API call or paid Actor run was made. No refund, fraud determination, or private booking reconciliation is implied.
