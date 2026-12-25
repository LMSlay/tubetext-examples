# Verify a hotel payment-update request before assuming a booking is cancelled

A hotel reservation can require a valid payment guarantee without having collected the stay charge. A payment-update email, a failed card verification and a cancelled reservation are three separate facts. Do not assume an unfamiliar email is legitimate just because it knows a reservation number, and do not assume a cancellation was unlawful or fraudulent based on one review.

This is a static checklist for hotel service research and reservation support. All cases and figures below are invented. No booking, payment, card data or account was accessed.

## Record the independent evidence

| What to check | Evidence |
| --- | --- |
| Original reservation | Confirmed hotel identity, booking channel, room type, dates, rate currency, deposit and cancellation terms. |
| Payment state | Distinguish a card guarantee, verification result, authorization hold, actual captured payment and any refund. A confirmation is not a receipt. |
| Payment-update request | Confirm it through the booking provider's genuine account or a known official support channel. Record whether that provider verifies the request and its deadline, not the card number. |
| Booking state | Current status in the genuine account or an independently verified provider response. |
| Replacement offer | New room attributes, dates, price/currency, taxes/fees, consent and whether a new reservation was actually confirmed. |
| Money movement | Posted payment/refund, separately from a cancellation email or promised reversal. |

If a message asks you to update payment details, do not click an unfamiliar link, send card details by email or chat, or ignore a potentially legitimate deadline. The [FTC's phishing guidance](https://consumer.ftc.gov/articles/how-recognize-avoid-phishing-scams) recommends contacting the company using a website or telephone number you independently know to be genuine. Obtain the actual update instructions from the trusted booking channel.

[Hyatt's payment and cancellation FAQ](https://www.hyatt.com/help/faqs/payment-and-cancellation) distinguishes the card needed to guarantee an online booking from any charge specified by its deposit policy. The actual reservation terms apply. Agoda's [Property Collect card guidance](https://partnerhub.agoda.com/how-do-i-manage-a-property-collect-booking/) describes a specific pay-at-hotel flow with card validation and a payment-detail update window typically given as 44 hours. Its [partner cancellation guidance](https://partnerhub.agoda.com/What-should-I-do-if-I-cant-accommodate-a-Property-Collect-booking/) describes conditions involving a 48-hour window or an invalid replacement card. These statements describe particular Agoda partner processes; they do not establish a universal grace period, authorize a cancellation, or apply automatically to a direct Hyatt booking or a different Agoda payment model. Verify the exact deadline on the booking itself.

## Synthetic decision table

| Case | Trusted booking/payment state | Message or offer | Conclusion |
| --- | --- | --- | --- |
| A | Confirmed; card guarantee only, charge not shown | Unknown email demands new card | Independently verify the request; payment not established. |
| B | Confirmed; genuine portal verifies update required | Deadline provided in trusted channel | Follow verified official update instructions before that deadline. No cancellation established. |
| C | Confirmed; payment already captured | Unverified email says reservation will be cancelled | Independently verify; do not infer cancellation or send new card data. |
| D | Provider independently confirms cancelled | Previous message unverified | Cancellation confirmed; message authenticity and cause still unknown. |
| E | Provider confirms cancelled; previously paid $300 | Refund promised, not posted | Cancellation confirmed; refund pending, not received. |
| F | Old ocean-view total $300 verified; new resort-view quote $450 same currency/dates/fees | New reservation not yet confirmed | $150 higher quote plus different room; no replacement booking yet. |
| G | New reservation confirmed at $450 | Old reservation/refund unresolved | New contract confirmed; old financial outcome still must be reconciled. |

Do not classify a message as authentic merely because it contains the property name or coincides with a cancellation. A genuine cancellation does not prove that an earlier message was genuine. If currencies, stay length, tax scope or room inclusions differ, do not compute a comparable price difference without reconciling them.

## Use public review data only for theme discovery

[TubeText Agoda & Booking.com Reviews API](https://apify.com/tubetext/agoda-reviews-scraper/output-schema) documents review text, dates, room and traveler information when present, and property responses. A team with authorized data can use a bounded review sample to look for themes such as card-validation communication, cancellation surprises or replacement-room disputes.

A fictional sample of 40 collected reviews with 3 reports of payment-update communication gives 3/40 = 7.5% of the collected review rows under that coding rule. It is **not** 7.5% of all reservations; people whose stays were cancelled may never appear in the sample. Don't infer booking status, card data, message authenticity, refund completion, misconduct or a property-wide failure rate from review text. Keep the original report, source, date, terms and sample coverage separate. For a live reservation, rely on the booking provider and your own records rather than the review API.

Do not store or publish payment card numbers, account credentials, booking IDs, private emails, or guest contact data in a research worksheet. No action on a reservation or payment is demonstrated here.
