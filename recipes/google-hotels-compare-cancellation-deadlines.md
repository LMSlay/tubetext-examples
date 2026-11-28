# Compare hotel cancellation deadlines, not just refundable labels

Two offers for the same hotel can have different cancellation terms. If plans may change, compare the **exact room and rate**, not the hotel's lowest displayed price or a generic “refundable” tag.

1. Match stay dates, room, guests, currency and total price. Record the seller and exact rate name; refundable, partial-refund and nonrefundable rates are not interchangeable.
2. On the seller's offer, record the last time a full refund is available, its time zone, what to do to cancel, and the fee after that point. Keep deposits, pay-at-property timing and no-show charges separate from the cancellation deadline.
3. Keep the local deadline as written. If you convert it to another time zone, record both times and the date. Don't fill in a missing hour by assuming midnight. [Google's Hotel Center policy](https://support.google.com/hotelprices/answer/6064419?hl=en) specifies hotel-local time for its “free cancellation until” label; confirm the exact seller terms before booking.
4. If you already booked, use the terms on that booking confirmation, not a new search result. A current listing does not establish the terms on an existing reservation.

## Fictional example: same room and dates in Tokyo

| Rate | Stay total | Full refund deadline |
| --- | ---: | --- |
| Prepaid Saver | $390 | None in this example |
| Flexible | $420 | Dec 8, 2026 at 18:00 Tokyo time |

That Flexible deadline is Dec 8 at **01:00 in Los Angeles**, not 18:00 there. In this example the flexible rate costs $30 more; if the deadline matters, plan around the confirmed local terms with some time to spare.

[TubeText Google Hotels Scraper](https://apify.com/tubetext/google-hotels-scraper) documents nightly and stay totals and optional vendor price offers. Use an existing export to shortlist comparable rates, then verify the seller's cancellation terms separately; the public example does not establish a cancellation-deadline field. Related: [Compare displayed nightly and stay totals](google-hotels-nightly-vs-stay-total.md).

This is a static comparison, not a live hotel offer, booking, cancellation, or Actor run.
