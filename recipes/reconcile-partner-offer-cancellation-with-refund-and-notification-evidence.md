# Reconcile partner-offer cancellation, refund and notification evidence separately

A hotel agreeing to waive a fee, an OTA confirming cancellation, money arriving back on a card, and a guest receiving notice are four different events. When researching hotel service complaints, preserve those distinctions rather than labeling a reservation "resolved" from one message.

A [traveller's report about two reservations](https://www.reddit.com/r/Bookingcom/comments/1yrl776/hotel_approved_free_cancellation_in_writing_but/) describes written permission from the property to cancel one of them, but an unresolved request through the booking platform. A [separate cancellation report](https://www.reddit.com/r/Bookingcom/comments/1yq6wlj/bookingcom_cancelled_my_booking_and_didnt_email_me/) describes discovering an alleged refund before seeing the cancellation in the app. These are self-reported experiences, not verified findings about the hotels, payment processors or platforms.

## Keep the evidence channels separate

1. **Reservation identity.** Use the original confirmation and an internal, non-public mapping of the exact reservation or room to the booking provider and supplier. Two reservations for the same property and dates can still have different owners, statuses and terms. Never cancel or mark a second order resolved merely because one matches the dates.
2. **Property approval versus actual cancellation.** Save the reservation-specific waiver communication and its conditions separately from the provider's current status and applied fee. A submitted request or verbal consent is not a confirmed cancellation.
3. **Refund reconciliation.** Use the relevant original payment, the actual fee, the provider's refund record and bank/card posting for the same reservation. A promise, initiated refund or cancellation with no fee does not prove the refund arrived. If there was no prepaid charge, there may be nothing to refund. Check the currency and any separate charges; do not assume a displayed refund equals the amount posted.
4. **Notification.** Record the actual message and delivery/acknowledgment separately. No email found is not proof the provider never sent one. Verify current booking status rather than relying on an inbox alone.

[Booking.com's accommodation terms](https://www.booking.com/content/terms.en-gb.html#b7) describe Partner Offers as supplied through partner companies. Their usual conditions differ from direct offers; support and reviews may be limited. Check the exact terms in force for the reservation. Do not infer the responsible party from the public property name.

## Authorized reservation workflows

For a business already authorized to manage applicable reservations using Booking.com's Demand API, the [post-booking guide](https://developers.booking.com/demand/docs/development-guide/application-flows/post-booking) explains retrieving specific orders and their status. The [v3.2 cancellation-fee waiver guide](https://developers.booking.com/demand/docs/orders-api/3.2/cancel-for-less) distinguishes a property that may consider a waiver from the request itself. The current details operation does not expose a direct approval flag, so the authorized operator should verify the actual reservation status and applied fee. These capabilities depend on the partner's permissions, booking channel, and API version; they are not guaranteed to apply to every Partner Offer. A fee-waiver request is not the ordinary confirmed-cancellation flow.

For a multi-room booking, verify the target reservation or service individually. An order-wide status is not sufficient to infer that every room was cancelled.

## Synthetic reconciliation examples

The target reservation is fictional B, which was prepaid 100 in a single currency. Reservation A is a different booking for the same dates, intended to remain active. Assume no additional charges. These are demonstration states, not real customer records.

| Case | Hotel response | Authorized provider state | Posted refund | Notice | What is established |
|---|---|---|---:|---|---|
| 1 | Waiver agreed | B still booked | 0 | none verified | Cancellation unconfirmed |
| 2 | Waiver agreed | B cancelled; fee 0 | 0 | received | Refund not yet reconciled |
| 3 | Waiver agreed | B cancelled; fee 0 | 100 | sent, receipt unverified | Money posted; receipt of notice unconfirmed |
| 4 | Approval for B | Different reservation A in response | unknown | unknown | Wrong reservation; do not apply evidence to B |
| 5 | Waiver requested | B cancelled; fee unknown | unknown | unknown | Fee and financial outcome unknown |
| 6 | Waiver requested | B cancelled; fee 10 | 90 | received | Actual fee remains; do not label fee waived |
| 7 | Waiver confirmed | B cancelled; fee 0 | 100 | received | Reconciled for B only; verify A separately |
| 8 | Public policy or review only | B status unknown | unknown | unknown | No reservation-level evidence |

## How to use public review analysis responsibly

[TubeText Agoda Reviews](https://apify.com/tubetext/agoda-reviews-scraper/output-schema) can help researchers categorize public review narratives by source, score, stay period, room label, text and property response where supplied. It does not include actual reservation identifiers, fee approvals, booking states, payment-ledger confirmation or notification receipts. Some cancelled or partner-supplied bookings may not generate a public review at all, so a sample of published comments cannot establish the rate of unsuccessful cancellations or refunds among all bookings.

Use public comments for theme discovery and authorized anonymized operational records for reconciliation. Preserve the source and sampling window; do not publish order references, guest identifiers, payment details or private messages. This guide is a static example only: no booking, waiver request, cancellation, refund, notification, or live API run was performed.
