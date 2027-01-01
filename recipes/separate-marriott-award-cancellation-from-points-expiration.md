# Separate Marriott award cancellation from points expiration

A hotel award reservation may be cancelable without a hotel fee yet still expose points to expiration. When comparing a cash fare with a points stay, verify the account deadline separately from the reservation's cancellation deadline.

## Two independent questions

[Marriott Bonvoy's program rules](https://www.marriott.com/en-us/loyalty/terms/default.mi), Section 1.4, require eligible account activity within a rolling 24-month activity window to retain points. The rules distinguish awards booked before forfeiture from cancellation after the applicable expiration date: if the award is canceled after that date without eligible activity extending it, the points associated with it expire. Lifetime Elite accounts are currently exempt from point expiration. Check the actual terms and [Marriott's explanation of qualifying activity](https://help.marriott.com/s/article/marriott-points-expiration-rules) for your membership and transaction.

Receiving or gifting a member-to-member points transfer is not a qualifying activity for this purpose. Do not infer a new expiration date from a pending transaction, a reservation timestamp or the new total points balance alone. Verify the account-specific expiration date after qualifying activity has been recognized.

The hotel's reservation cancellation fee is another condition. Section 3.2 of the same rules discusses award booking terms. An on-time cancellation is not itself proof of a usable balance.

## Worked example: a booking crosses the expiration date

Assume a fictional non-Lifetime member's actual confirmed account expiration date **after booking** is January 12. A March stay is already validly redeemed using 40,000 points; the account had 70,000 before the booking and 30,000 unredeemed after it. The hotel's fictional penalty-free cancellation deadline is March 1. Assume both the property terms and award restoration terms otherwise allow full points restoration before the account expiration date.

These are alternate outcomes, not successive actions.

| Event | Property cancellation fee in this example | Usable points restored from the 40,000-point reservation |
| --- | ---: | ---: |
| Cancel Jan 10, before both deadlines, full restoration posts | $0 | 40,000 |
| Cancel Jan 20, after account expiration, no qualifying extension | $0 | 0 |
| Cancel Jan 20, eligible activity before expiry confirmed a later expiration and full restoration posts | $0 | 40,000 |
| Keep and complete the already-valid award booking | $0 cancellation fee | 0 restored; the award was used |

In the second case, the 30,000 unredeemed points have also expired under the assumptions. The 40,000 redeemed points need not have prevented the booking from remaining valid, but canceling it after their applicable expiration date forfeits that value. If they are restored before expiration, the 70,000 total is still subject to the actual applicable account deadline. The third row assumes an account-confirmed extension, not simply a submitted qualifying transaction.

A same-room cash alternative of $320 gives a simplified 0.8 cents per point for a completed 40,000-point stay. If the traveler chooses to use $0.008 per point for decision analysis, losing 40,000 usable points represents $320 of their assumed opportunity cost even if the hotel charges $0. That is not a cash charge, redemption value guarantee or Marriott refund. If the traveler would never redeem those points for other stays, their subjective opportunity cost could be lower.

For a separate fictional late-cancellation scenario, let the award have a $60 cash penalty and the alternative cash booking a $20 cash penalty. With 40,000 points forfeited, the modeled cancellation burden is $380 versus $20, while the card charges remain $60 and $20. Do not add the cash price of an unused stay to these hypothetical penalties.

## Before replacing a reservation

- Record exact booking type and private account expiration, including whether the latter applies to the points used.
- Record the cancellation deadline and any fee, in the property's local time.
- Compare actual alternatives at matched dates, room, party size and currency; do not cancel the old booking first to see whether a new one will work.
- Obtain confirmation of any extension and the usable restored balance; treat missing or incomplete terms as unknown.
- Keep free-night certificates and other awards separate; this is a points-only example, not an extension or restoration promise for certificates.

[TubeText Google Hotels](https://apify.com/tubetext/google-hotels-scraper) can provide public hotel cash-rate snapshots for matched search criteria. It cannot determine an authenticated member's points expiration or award availability, verify restoration, or cancel bookings. This static illustration used 15 date-independent balance and value checks; no live reservation, account or Actor was run.
