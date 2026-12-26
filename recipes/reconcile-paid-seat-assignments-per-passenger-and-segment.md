# Reconcile paid seat selections per traveler and flight segment

A fare quote, ticket purchase, optional seat-selection payment and actual seat assignment are distinct records. A booking can be ticketed and a seat fee paid while one traveler has no confirmed assignment, especially on a connecting itinerary.

## Reconcile the exact service

1. Record the quoted fare and currency separately from optional charges. Save the authorized receipt and whether it identifies a particular traveler, flight segment, seat or service category. An overall booking payment is not by itself a receipt for every optional item.
2. In the operating carrier's authorized booking view, confirm each traveler and segment separately. Record the marketing and operating flight identifiers, departure date, assigned seat or category, timestamp and any changes. A seat request, a selected seat on a third-party interface and a current confirmed assignment are not interchangeable.
3. After travel or a documented cancellation of the service, compare what was actually supplied with the charge's precise scope. A different seat position does not necessarily mean the paid service was undelivered; the terms of the paid selection matter. Save the relevant contemporaneous confirmation and correspondence.
4. Track a refund to the original payment method separately from a voucher or loyalty credit. A promised refund is not a posted refund. Credit face value is not cash returned, and eligibility or expiry may constrain its value.

[Expedia's terms](https://www.expedia.com/legal/terms) explain the airline's control over seating and limits of specific-seat guarantees. For trips covered by US rules, the [DOT refund guidance](https://www.transportation.gov/individuals/aviation-consumer-protection/refunds) addresses paid optional services not supplied. The [DOT small-business compliance guidance](https://www.transportation.gov/sites/dot.gov/files/2024-12/Refund%20Final%20Rule%20Small%20Business%20Compliance%20Guidance.pdf#page=5) notes that an individual service failure may need to be reported to the operating carrier; responsibilities for ancillary-service refunds depend on who collected the charge and which airline operated the flight. Do not infer who owes a refund from the booking website alone. This is a reconciliation checklist, not a determination of an individual's entitlement.

## Fictional two-segment example

Three travelers purchased a defined seat-selection service at USD 20 per traveler per segment. The six charge records total USD 120. These are invented records, not a real passenger's booking.

| Traveler | Segment | Charge | Latest airline assignment before departure | Actual paid service |
|---|---|---:|---|---|
| A | Outbound | 20 | Confirmed | Unknown before travel |
| B | Outbound | 20 | Confirmed | Unknown before travel |
| C | Outbound | 20 | Missing | Unknown; investigate |
| A | Return | 20 | Confirmed | Unknown before travel |
| B | Return | 20 | Requested, not confirmed | Unknown; investigate |
| C | Return | 20 | Confirmed | Unknown before travel |

Four of six selection records are currently confirmed. The USD 40 associated with the missing and requested assignments is an amount to reconcile, not an automatic refund. If the carrier later separately verifies one USD 20 service was not delivered, the other remains unresolved; do not report a USD 40 confirmed claim. If the merchant then offers a USD 20 travel credit, record that as an offer until accepted/posted; even an accepted posted credit still leaves cash returned at USD 0 unless separate cash payment evidence exists.

## Where TubeText fits

[TubeText Google Flights API](https://apify.com/tubetext/google-flights-scraper) supplies public fare snapshots, airlines, stops and times. It is not a booking service. Use its [published output schema](https://apify.com/tubetext/google-flights-scraper/output-schema) to organize candidate flight observations. Its data does not confirm private booking records, passenger-seat assignments, optional-service payments, refund eligibility, boarding or credit balances. Actual carrier and merchant records must be obtained separately with appropriate authorization. Never include booking codes, traveler names or payment identifiers in public research examples.

Static example only. No booking, payment, flight, account or live Actor call was made for this example.
