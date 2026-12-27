# A pay-at-property hotel quote is not proof of a live reservation

A hotel can still display a room price while a particular guest's reservation needs a payment update. A [front-desk account posted on December 27, 2026](https://www.reddit.com/r/TalesFromTheFrontDesk/comments/1yummsj/the_day_after_christmas_a_medical_emergency_ghost/) illustrates that situation: the manager describes three payment-at-property reservations with declined cards; one guest supplied updated information and two reservations were cancelled. This is a self-reported example, not a verified hotel incident or a universal cancellation deadline.

## Track three separate facts

1. **Offer:** What hotel, room/rate, dates, guests, currency and price were observed, and when?
2. **Reservation:** Is the specific reservation currently confirmed, cancelled or unverified in the official booking record?
3. **Guarantee/payment:** Does that booking have any unresolved payment or card-update requirement under its particular terms?

The [TubeText Google Hotels output](https://apify.com/tubetext/google-hotels-scraper/output-schema) can provide hotel identity, stay dates, adult count, currency, displayed rate, optional `bookingOffers` and a `priceIncludesTaxesAndFees` flag. Those are useful for comparing fallback accommodation, not reading a guest's reservation or card status. A priced result or its disappearance never establishes the status of an existing booking.

Booking.com documents a separate [Credit Card Status API](https://developers.booking.com/connectivity/docs/credit-card-status-api/understanding-the-credit-card-status-api) for qualifying partners with Smart Pay-at-Property and the Reservations API. Verification can occur after booking; its status may change. Its [reporting test documentation](https://developers.booking.com/connectivity/docs/self-assessment-reporting) explicitly distinguishes an invalid-card report from cancellation. The [reservation-change guide](https://developers.booking.com/connectivity/docs/reporting-api/b_xml-reporting) says the card-update deadline depends on reservation timing. Do not assume one deadline applies to all bookings or vendors.

For an actual trip, use the original booking account or verified hotel/booking-provider support, not links in unexpected payment messages. Do not put a confirmation number, PIN, card data or other guest identifiers into a public hotel-price query. Partner status access requires proper authorization; an ordinary traveler does not need to integrate a partner-only API.

## Example acceptance checks

The following are fictional records. "Current" means verified in the authoritative booking record, not inferred from a search result.

| Current reservation | Current guarantee information | Public rate search | Appropriate interpretation |
| --- | --- | --- | --- |
| Confirmed | Update required | €110/night | Booking still recorded, payment action outstanding |
| Confirmed | Valid when checked | €110/night | Booking recorded; no outstanding issue in that check |
| Cancelled | Unknown | €95/night | Old reservation cancelled; €95 is a separate offer, not reinstatement |
| Not verified | Old email says confirmed | €95/night | Current status unknown; verify the booking first |
| Confirmed | Unverified | No results | Booking confirmed in its own record; search visibility says nothing about guarantee |
| Confirmed | Earlier invalid alert; newer verified valid status | €110/night | Use the newer verified state, not the stale alert |
| Confirmed | Unknown | Source error | Guarantee unknown; offer search failed |
| Cancelled | Latest verified valid card | No results | Valid card does not reinstate a cancelled reservation |

## Fallback quote checklist

If a traveler needs alternatives, compare the same destination and stay window, party and room requirements, currency and total with applicable taxes/fees. Check the vendor's current quote, terms, availability and cancellation conditions directly. Separate the prospective replacement price from any outstanding cost of the original booking. A new offer is not a refund, charge authorization, booking or room allocation. Do not automatically cancel or create a booking because an alert or price changed.

These are static reasoning examples, not live reservation access, card verification, hotel availability testing or a booking-engine integration.
