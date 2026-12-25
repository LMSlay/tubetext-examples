# Hotel website, booking offer, and booking seller are different fields

A hotel property may have its own official website and several booking offers on the same comparison page. Seeing the hotel name or website beside a price does not establish that the cheapest offer is direct.

A recent [front-desk discussion](https://www.reddit.com/r/TalesFromTheFrontDesk/comments/1ys6xqj/youre_the_one_who_booked_it/) describes a guest who believed she had booked on the hotel's website while the staff's booking record indicated an intermediary. The report and comments are self-reported, not a determination of misconduct or who was legally responsible for a particular refund.

[Google's hotel booking-link documentation](https://support.google.com/google-ads/answer/9238462?hl=en) distinguishes property information and website links from date- and occupancy-specific booking offers. An offer may be advertised or unpaid; neither advertising status nor position alone identifies the contractual seller.

## Keep the offer attached to its own vendor

The [TubeText Google Hotels API output schema](https://apify.com/tubetext/google-hotels-scraper/output-schema) describes:

- Property-level `website`, location and identifiers.
- Optional `bookingOffers` with `vendor`, `pricePerNight`, `totalPrice`, `priceText`, `isOfficialSite`, `isAd` and `roomTypes`.
- `cheapestVendor`, the vendor of the lowest observed price.

Keep those values with the original property, dates, occupancy, currency and observation time. Preserve missing values as unknown. A property website is not a per-offer checkout link. An official-site flag is an observed classification, not independently verified contract evidence.

## Fictional two-night comparison

All names, flags and prices below are invented. Assume the same room, dates, occupancy, currency and comparable tax basis for this illustration.

| Booking vendor shown | Total USD | Official-site flag | Ad flag |
|---|---:|---|---|
| Example Hotel | 240 | true | true |
| Example Travel | 215 | false | false |
| Example Booking Partner | 225 | unknown | false |

The cheapest observed offer is Example Travel at $215. The difference from the labeled official-site offer is $25 (10.42% relative to $240). Do not substitute the property's website into that cheapest offer. The hotel's advertised offer can still be direct; Example Travel's unpaid listing is still an intermediary label. The third offer cannot be classified from the missing flag.

If room types, inclusions, currency, tax scope or cancellation conditions differ, mark the price comparison as conditional rather than treating the difference as a like-for-like saving.

## Before payment

1. Verify the property independently. Use the known official brand or hotel domain rather than relying on an ad label or a similar-looking URL.
2. On the intended booking page, review the destination, full price, room and rate rules, supplier identity and cancellation/contact terms. A hotel may legitimately use a separate booking engine; a different domain is not by itself fraud.
3. If you book, retain the confirmation and applicable terms privately. The actual merchant and the party that manages changes may be different. Confirm from the transaction records rather than guessing from the vendor label in an earlier price snapshot.
4. If evidence is missing, record it as unknown. An offer is not a reservation, payment or confirmation of a cancellation right.

For a travel-price comparison workflow, [TubeText Google Hotels](https://apify.com/tubetext/google-hotels-scraper) supplies public price observations and optional booking-site comparisons. Its documented output does not establish final checkout navigation, contractual seller, booking confirmation, card charge, refund status or cancellation authority. Consult the [current pricing](https://apify.com/tubetext/google-hotels-scraper/pricing) before making a run.

This checklist is a static example. No reservation, payment, Actor run or live checkout verification was performed.
